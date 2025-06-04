# SSH for Github Actions

- [SSH for Github Actions](#ssh-for-github-actions)
  - [Platform availability:](#platform-availability)
  - [Conditions and Limitations](#conditions-and-limitations)
  - [Workflow for users](#workflow-for-users)
    - [VSCode](#vscode)
  - [Linux](#linux)
  - [Windows](#windows)
    - [RDP](#rdp)
  - [(For META Employees) Debugging using AWS SSM](#for-meta-employees-debugging-using-aws-ssm)
    - [Conditions and Limitations](#conditions-and-limitations-1)
    - [Usage](#usage)


## Platform availability:

- [x] Linux (https://github.com/pytorch/pytorch/pull/62280)
- [x] Windows (https://github.com/pytorch/pytorch/pull/63440)

## Conditions and Limitations

* **The job must still be running when you ssh into the machine.**  If the job is finished running, you cannot ssh in.
* **The job must be on a Meta AWS account runner.** To check this, look for the `Set up runner` step in the job. If the `Runner type` is prefixed with or contains `lf.`, this is not an Meta AWS account runner. Add the `no-runner-experiments` label to the PR and rerun the entire workflow to ensure you run on an Meta AWS account runner. With the migration to Linux Foundation firmly in place, Linux Foundation runners don't allow ssh access anymore for security reasons.
* Only works on your own PRs.  If you want to ssh into a job running on the main or someone else's job, see the below section about aws ssm.
* You will be removed from the machine after 2 hours.
* Only works for users who are connected to the Meta VPN
  * No current planned support for outside collaborators
* Public keys for ssh are pulled from Github using `https://github.com/${github.actor}.keys`
    * Example: https://github.com/seemethere.keys

## Workflow for users

1. Push a new commit / re-run completed workflows, see below for re-running jobs through the Github UI <br>
    <img height="100" alt="image" src="https://github.com/pytorch/pytorch/assets/44682903/f6b3a114-ae25-4466-b9c9-ac9aa0f7db9b"> or <img height="100" alt="image" src="https://github.com/pytorch/pytorch/assets/44682903/6addb042-93a3-4462-a3bb-858196938bfa"> <br> Unfortunately, jobs can only be rerun after all jobs in the workflow are finished.
2. Traverse to logs for a `build` or `test` job that runs the `Setup SSH` step added (currently all of our linux workflows have this enabled)
   <br> <img width="622" alt="image" src="https://github.com/pytorch/pytorch/assets/44682903/8cfbe3fe-305b-4676-a6bb-a2d5e57ead71">
3. Use the SSH command provided to log into the node (do this immediately, as the job will start cleaning up if it reaches the end without any active SSH session):
   <br> <img width="948" alt="Screen Shot 2021-08-04 at 11 49 25 AM" src="https://user-images.githubusercontent.com/1700823/130687653-b74ce62e-0e7b-40b0-9957-5d157a6b0c62.png">

### VSCode

VSCode's remote SSH extension works with both Linux and Windows CI machines. Add them as you would any other SSH remote, with `cmd + shift + P > SSH: New Remote` and use the address `runneruser@https://ec2....compute-1.amazonaws.com` as provided to you in the GitHub CI logs. On Windows you can directly open VSCode to the `pytorch` folder with the command:

```bash
[your mac] $ export HOST=runneruser@ec2-3-238-198-8.compute-1.amazonaws.com
[your mac] $ code --folder-uri vscode-remote://ssh-remote+$HOST/c:\\actions-runner\\_work\\pytorch\\pytorch
```

## Linux
Once you are connected through ssh, you may need to enter a docker container. Run `docker ps` to check if there are any docker containers running. Note that your CI job might be in the process of initiating a docker container, which means it will not show up yet. It is best to wait until the CI job reaches a step where it is building pytorch or running pytorch tests. If the job does have a docker container, run `docker exec -it CONTAINER_ID /bin/bash` to connect to it (or simply run `docker exec -it $(docker ps | awk 'NR==2 {print $1}') /bin/bash` directly to parse the CONTAINER_ID).

Now you can find the pytorch working directory, which could be ~/workspace or ~/project, and run commands locally to debug the failure.


## Windows
* To set-up the same CI environment run: `C:\actions-runner\_work\pytorch\pytorch\build\win_tmp\ci_scripts\pytorch_env_restore.bat`
* The *Windows* workspace is currently located at `C:\actions-runner\_work\pytorch\pytorch`
* To use other shells for *Windows* just append the shell you'd like to run to your ssh command like:
  * `ssh runneruser@ec2-3-238-136-38.compute-1.amazonaws.com -- bash.exe`
* To run a particular test use the Miniconda Python: `C:\jenkins\miniconda3\python.exe test_profiler.py`

### RDP

For certain Windows failures, it may be useful to have a full [Remote
Desktop](https://docs.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-clients) connection. To use remote desktop, get a RDP client ([Mac App Store](https://apps.apple.com/us/app/microsoft-remote-desktop/id1295203466?mt=12)) and:
1. The Windows EC2 machines only allow SSH connections on port 22, so make a tunnel for the RDP port (default 3389) to your local machine and set a password:

```bash
# change the EC2 hostname to the one given to you in the GitHub Actions logs
[your mac] $ ssh -L 3389:localhost:3389 runneruser@ec2-3-238-198-8.compute-1.amazonaws.com

# set a password for the 'runneruser' account (it must have upper
# and lowercase letters, a number, and be at least 8 characters)
[windows] $ net user runneruser <some password>
```

2. Open the RDP client, add a new PC with the hostname `localhost`

3. Connect to it by double clicking, use the username `runneruser` with the password you just created. You should see the remote desktop window open.

* **Old reference**: Detailed instructions [for debugging Windows with SSH on CircleCI](https://github.com/pytorch/pytorch/wiki/Debugging-Windows-with-Remote-Desktop-or-CDB-(CLI-windbg)-on-CircleCI).

## (For META Employees) Debugging using AWS SSM

AWS SSM can be used to log into _any_ currently running EC2 instances whether or not your SSH key has been added to the particular instance.

This can be used to debug currently running jobs on PRs or trunk.

### Conditions and Limitations
* You must be connected to the META VPN
* The runner must be from the AWS Meta account (see above about how to confirm this)
* You must have access to the AWS account (`bunnylol cloud fbossci`)
* Download the [session manager plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html) for AWS CLI (`aws ssm start-session` will fail silently without it)
* Jobs will not wait for your session to finish before concluding and starting a new job, and nodes will still be reaped on their regular schedule. There is no extra hold on the machine, and the 2 hour timeout does not apply here, so sessions will most likely end immediately at the next reap cycle.

### Usage
```bash
aws ssm start-session --target "<instance_id>" --region "<region>"
```

Example:

```bash
aws ssm start-session --target i-0099d5a07d34e8904 --region us-east-1
```

---
Page maintainers: @pytorch/pytorch-dev-infra
<br>
Last verified: 2025-06-04
<br>
Everything except the windows section should be correct and up to date
