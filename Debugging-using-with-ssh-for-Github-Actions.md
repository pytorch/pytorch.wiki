# Debugging CI jobs by accessing runner pods (kubectl exec)

> **Note:** SSH-ing directly into GitHub Actions runners is **no longer available**.
> PyTorch CI now runs on Actions Runner Controller (ARC) pods on an EKS cluster, so
> interactive debugging is done with `kubectl exec` against the runner pod instead of
> SSH. This page replaces the old "Debugging using SSH for GitHub Actions" instructions.

This is the ARC-world equivalent of SSH-based GitHub Actions debugging: it lets oncalls
and power users get a shell inside a running CI pod to investigate failures.

## Alternative: reproduce a failure without pod access (`gpu-dev repro`)

If you only need to *reproduce* a CI failure and don't strictly need a shell on the live
runner pod, the Meta-internal `gpu-dev` tool can spin up a fresh GPU box, check out the
failing ref, build it, run the failing test, and drop you in to fix it -- no kubectl/EKS
access required, and the original CI job does not need to still be running:

```
gpu-dev repro <ref> <test-file> <test-id> --gpu-type <gpu-type>
```

For example:

```
gpu-dev repro 9082cdc0be87 test/inductor/test_torchinductor.py GPUTests.test_conv2d_backward_parametrized_dilation_2_stride_1_padding_1_kernel_1_channels_groups3_nhwc_False_cuda --gpu-type b200
```

`<ref>` accepts either a commit hash or a PR number (`pr/12345`). The build runs off-pod
(~100s, then cached for everyone), so repeated repros of the same ref are fast. For the
full feature set (sub-second reservations, the Python SDK, multinode `gpu-dev submit`), see
the announcement: [Sub-second GPU-boxes on PyTorch viable/strict](https://fb.workplace.com/groups/gpudev/permalink/987777764242783)
(Meta-internal).

Use the `kubectl exec` flow below when you specifically need to inspect the live runner pod
(its filesystem, processes, or in-flight state) rather than just reproduce the failure.

## Conditions & limitations

- The job **must still be running** — you cannot access a pod for a finished job, since
  runner pods are ephemeral and are deleted shortly after the workflow completes.
- You must be **connected to the Meta corporate VPN**.
- You need access to the AWS account hosting the cluster (see [Cluster details](#cluster-details)).
- **Only the Meta fleet is accessible for debugging.** The Linux Foundation (`lf-`)
  clusters are not open to interactive access — you cannot `kubectl exec` (or SSH) into
  jobs that landed on an `lf-` runner. If your job ran on an LF runner, re-run it on the
  Meta fleet first (see [Forcing CI onto the Meta fleet](#forcing-ci-onto-the-meta-fleet)).
- A missing workflow pod usually means the job is still initializing or awaiting
  scheduling — wait and retry.

## Prerequisites

- Meta corporate VPN connection.
- AWS credentials for an IAM principal mapped to the target cluster's admin role. The role
  is defined per cluster in `clusters.yaml` under `access_config.cluster_admin_role_names`:
  `osdc_gha_prod` for the Meta production clusters and `osdc_gha_staging` for the staging
  clusters. At Meta, obtain these with the `cloud_corp` CLI (see Step 2).
- `kubectl` installed and on your `PATH`.

## Step 1: Identify the pod name

The runner pod name is printed in the GitHub Actions job log under **Step 1 ("Set up
job"), line 2**. You can jump straight to it with:

```
https://github.com/pytorch/pytorch/actions/runs/<run_id>/job/<job_id>#step:1:2
```

There are two pods per job:

- **Runner pod** (`<runner-name>`): a lightweight orchestrator.
- **Workflow pod** (`<runner-name>-workflow`): the heavy compute pod where the workflow
  steps actually run. Its PID 1 is `tail -f /dev/null`. This is the one you usually want.

All pods live in the `arc-runners` namespace.

### Which cluster is the pod on?

CI now spans several EKS clusters across multiple regions (see [Cluster details](#cluster-details)),
so the runner name only narrows down the cluster *family* by its prefix:

- `mt-...` — Meta production clusters (`pytorch-arc-cbr-production` in us-east-2,
  `pytorch-arc-cbr-production-uw1` in us-west-1, `meta-prod-aws-ue1` in us-east-1).
- `c-mt-...` — Meta staging/canary clusters (`meta-staging-aws-uw1` in us-west-1,
  `meta-staging-aws-ue1` in us-east-1).
- `lf-...` — Linux Foundation fleet. Not accessible for debugging; re-run the job on the
  Meta fleet (see [Forcing CI onto the Meta fleet](#forcing-ci-onto-the-meta-fleet)).

If you are not sure which cluster within a family ran the job, configure access to each
candidate (Step 2) and run `kubectl get pod <runner-name>-workflow -n arc-runners` against
each until one returns the pod.

### Forcing CI onto the Meta fleet

Jobs can be scheduled onto either the Meta (`mt-`) or Linux Foundation (`lf-`) fleet, but
only the Meta fleet is reachable for `kubectl exec` debugging. To guarantee your PR's jobs
run on the Meta fleet, apply the **`no-runner-experiments`** label to the PR (for example,
[pytorch/pytorch#179286](https://github.com/pytorch/pytorch/pull/179286)) and re-trigger
CI. This opts the PR out of LF runner experiments so the jobs land on `mt-` runners you can
access.

## Step 2: Configure EKS access

Get AWS credentials for the cluster's admin role, then point `kubectl` at the cluster.
The example below targets the Meta production `pytorch-arc-cbr-production` cluster in
us-east-2; swap the account, role, cluster name, and region for the cluster you need (see
[Cluster details](#cluster-details)):

```bash
# At Meta, fetch creds for the cluster's admin role via cloud_corp.
cloud_corp aws get-creds -o cli 308535385114 -r osdc_gha_prod

aws eks update-kubeconfig \
  --name pytorch-arc-cbr-production \
  --region us-east-2 \
  --alias pytorch-arc-cbr-production
```

If you are running inside a corp proxy environment that does not whitelist
`*.eks.amazonaws.com` (e.g. a Claude Code session), `aws eks`, `kubectl`, and `helm` calls
will hang. Bypass the proxy for the EKS API:

```bash
export NO_PROXY="${NO_PROXY:-},.eks.amazonaws.com"
export no_proxy="${no_proxy:-},.eks.amazonaws.com"
```

## Step 3: Debug the pod (the SSH alternative)

**Get an interactive shell** into the compute pod:

```bash
kubectl exec -it <runner-name>-workflow -n arc-runners -- /bin/bash
```

**Run ad-hoc commands** without an interactive session:

```bash
kubectl exec <runner-name>-workflow -n arc-runners -- ps aux
kubectl exec <runner-name>-workflow -n arc-runners -- ls -la /__w/
kubectl exec <runner-name>-workflow -n arc-runners -- cat /etc/os-release
kubectl exec <runner-name>-workflow -n arc-runners -- env
```

**Inspect the runner (orchestrator) pod** if needed:

```bash
kubectl exec <runner-name> -n arc-runners -- ps aux
```

## Holding a pod open for investigation

Because pods are deleted shortly after the job ends, pause a running step's process to
keep the pod alive long enough to investigate. The Actions job will still eventually time
out, but the pause buys you time:

```bash
# find the process you want to freeze
kubectl exec <runner-name>-workflow -n arc-runners -- ps aux

# freeze it (pod stays alive, step is paused)
kubectl exec <runner-name>-workflow -n arc-runners -- kill -STOP <pid>

# resume it when you're done
kubectl exec <runner-name>-workflow -n arc-runners -- kill -CONT <pid>
```

## Cluster details

The runner namespace is `arc-runners` on every cluster. The clusters are defined in
[`osdc/clusters.yaml`](https://github.com/pytorch/ci-infra/blob/main/osdc/clusters.yaml) —
consult it for the current source of truth, as the fleet changes over time.

| Cluster (`cluster_name`)         | Region      | Runner prefix | Admin role         | Tier            |
|----------------------------------|-------------|---------------|--------------------|-----------------|
| `pytorch-arc-cbr-production`     | `us-east-2` | `mt-`         | `osdc_gha_prod`    | Meta prod (H100/B200) |
| `pytorch-arc-cbr-production-uw1` | `us-west-1` | `mt-`         | `osdc_gha_prod`    | Meta prod (H100) |
| `meta-prod-aws-ue1`              | `us-east-1` | `mt-`         | `osdc_gha_prod`    | Meta prod       |
| `meta-staging-aws-uw1`           | `us-west-1` | `c-mt-`       | `osdc_gha_staging` | Meta staging    |
| `meta-staging-aws-ue1`           | `us-east-1` | `c-mt-`       | `osdc_gha_staging` | Meta staging    |

The Linux Foundation (`lf-`) clusters are intentionally omitted: they are not open to
interactive debugging, so route your job onto the Meta fleet instead (see
[Forcing CI onto the Meta fleet](#forcing-ci-onto-the-meta-fleet)).

These Meta clusters live in AWS account `308535385114`. State and lock tables always live
in `us-west-2`, independent of the cluster's own region.

## Notes

- Workflow pods use the `kubernetes-novolume` container mode.
- Zombie `[git] <defunct>` processes are common and harmless.
- Runner pods are ephemeral and are deleted shortly after the workflow completes.
- If the `-workflow` pod does not exist yet, the job is likely still initializing or
  awaiting scheduling.

---
Page maintainers: @pytorch/pytorch-dev-infra
<br>
Last verified: 2026-06-22
