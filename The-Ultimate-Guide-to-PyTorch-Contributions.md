Thank you for considering contributing to PyTorch. The contribution process for PyTorch is similar to most open source projects on Github, involving a healthy amount of open discussion between the maintainers, core developers and the broader community.

#### Table of Contents
- [All the ways to contribute](#all-the-ways-to-contribute)
- [Getting Started with Documentation changes](#getting-started-with-documentation-changes)
- [Getting Started with Pull Requests](#getting-started-with-pull-requests)
  - [Familiarize yourself with the codebase](#familiarize-yourself-with-the-codebase)
  - [Setup the developer environment](#setup-the-developer-environment)
  - [Submitting a change](#submitting-a-change)
  - [Keep up with PyTorch Developments](#keep-up-with-pytorch-developments)

----

## All the ways to contribute
There are many ways to contribute to the PyTorch project, and we value them all. Most open source contributors start with small improvements, and ramp up the scale of their work as they become more familiar with the project and the community. Here are some pathways to becoming a PyTorch contributor, listed in no particular order:

<details>
<summary><b>Community Discussions</b></summary>
PyTorch has an active community of users, researchers, and developers. We tend to congregate on the <a href="https://discuss.pytorch.org">PyTorch User Forum</a> and <a href="https://dev-discuss.pytorch.org">PyTorch Developer Forum</a>. Participating in conversations here is a great way to learn about PyTorch and contribute your expertise to the community. 
<br> 
PyTorch developers also engage in discussions around design and feature-level changes at the PyTorch RFC repo and Slack channel (<a href="Sharing-design-documents-for-discussion">read more</a>).

</details>

<details>
<summary><b>Tutorials</b></summary>
If you are already a user of PyTorch, good places to start contributing are the PyTorch tutorials. The PyTorch tutorials are mainly authored by community members, and we always welcome new contributions or updates to existing tutorials. Learn more about <a href="https://github.com/pytorch/tutorials/#contributing">contributing to PyTorch tutorials</a>.

</details>

<details>
<summary><b>Documentation</b></summary>
We aim to produce high-quality documentation, but typos or other inaccuracies may creep in. If you find something to fix or improve, please send in a pull request. The <a href="#getting-started-with-documentation-changes">docs guide</a> contains resources for you to start submitting documentation updates.

</details>

<details>
<summary><b>Reporting Issues</b></summary>
If you happen to run into some unexpected behavior, you can help by creating an issue (if a similar one doesn't already exist on the <a href="https://github.com/pytorch/pytorch/issues">issue list</a>). Use the Bug Report template and supply as much information as you can, and any additional insights/guesses you might have. When reporting an issue, it's helpful to narrow down the problematic behavior to a minimal reproducible example. See <a href="Finding-or-Reporting-Issues">Finding or Reporting Issues</a> to get started.

</details>

<details>
<summary><b>Reproducing and Investigating Issues</b></summary>
Another valuable way to contribute is by <a href="https://github.com/pytorch/pytorch/labels/needs%20reproduction">reproducing open issues</a>. Sometimes the problematic behavior may be isolated to specific environments, or the reported issue is too broad. By repro'ing, you can add details about the problematic behavior, perhaps even further narrow it down towards a root cause, and offer your insights that can help developers to troubleshoot the problem.

</details>

<details>
<summary><b>Proposing New Features</b></summary>
We welcome ideas for new features in PyTorch! A great way to share it with the community is by <a href="How-to-propose-feature-changes-to-PyTorch">drafting an RFC</a> (request for comments), especially if you have fleshed out the design and would like it reviewed. For more casual ideas, the <a href="https://dev-discuss.pytorch.org">Dev-Discuss</a> forum is a good place to start.

</details>

<details>
<summary><b>Submitting Pull Requests</b></summary>
Fixing existing issues or implementing new features require changes to the codebase. We accept new code contributions via Github Pull Requests. We can't accept any changes unless you sign the <a href="https://github.com/pytorch/pytorch/issues/85559">PyTorch Contributors License Agreement</a>. You will need to set up your developer environment, find an issue to work upon, and submit your changes for review. The <a href="#getting-started-with-pull-requests">PR guide</a> below contains resources for you to start submitting your changes to PyTorch.

<b>Important</b>: Only PRs that address issues labeled actionable will be considered for review. PRs for non-actionable issues will be closed without. If the issue you want to work on is not yet marked actionable, please engage on the issue first to help move it to that state before submitting a PR.


</details>

<details>
<summary><b>Advocate for PyTorch</b></summary>
As a PyTorch user, you are already a valued member of our community. Using PyTorch in your projects, examples, demos, workshops, and blogs goes a long way in raising awareness for PyTorch and the community. Please reach out to <a href="mailto:marketing@pytorch.org">marketing@pytorch.org</a> for any support with sharing your work.

</details>


----


## Getting Started with Documentation changes
[PyTorch documentation](https://pytorch.org/docs) is generated from docstrings in the python source using Sphinx. This generated HTML is copied to the [`main`](https://github.com/pytorch/docs/tree/site/main) folder in the `site` branch of [pytorch/docs](https://github.com/pytorch/docs/tree/site) repo, and is then served via GitHub pages. 

You need to [build and install](#setup-the-developer-environment) PyTorch before you can develop on the docs. 

Here are some resources for developing PyTorch docs:
- [Building the docs](https://github.com/pytorch/pytorch/blob/main/CONTRIBUTING.md#building-documentation)
- [Previewing changes to docs](https://github.com/pytorch/pytorch/blob/main/CONTRIBUTING.md#previewing-documentation-on-prs)
- [Testing docs](https://github.com/pytorch/pytorch/blob/main/CONTRIBUTING.md#adding-documentation-tests)
- [Docstring Guidelines](https://github.com/pytorch/pytorch/wiki/Docstring-Guidelines)

-----

## Getting Started with Pull Requests
Here are some resources that can help you contribute pull requests.

While you can use any tool you want to work on a PR (including AI coding tools, fuzzers, linters), the PR being submitted is your own responsibility and must follow the appropriate coding practices within our codebase. Maintainers will not review the PR if it is not associated with an issue with the [`actionable`](https://github.com/pytorch/pytorch/issues?q=is%3Aissue%20state%3Aopen%20label%3Aactionable) label and until it is following common coding practices inside the codebase (described below) and will deal with repeated, low quality PR, similarly to spam on the repo. When in doubt about anything, please ask on the issue for guidance.

### Familiarize yourself with the codebase
- [[Core Frontend Onboarding]]
- [Codebase structure](https://github.com/pytorch/pytorch/blob/main/CONTRIBUTING.md#codebase-structure)
- [Developer docs and notes](https://github.com/pytorch/pytorch/wiki#developer-docs)
- [Workflow docs and notes](https://github.com/pytorch/pytorch/wiki#workflow-docs)

### Setup the developer environment
- [[Install Prerequisites|Developer Environment Prerequisites]]
- [[Fork, clone, and checkout the PyTorch source|Fork Clone and Checkout]]
- [[Install Dependencies]]
- [[Build PyTorch from source|Build-PyTorch]]
    - [[Debugging your PyTorch build|Debugging PyTorch Build]]
- [[Tips for developing PyTorch|Development Tips]]
- [[PyTorch Workflow Git cheatsheet|PyTorch Workflow Cheatsheet]]

### Submitting a change
- [[Overview of the Pull Request Lifecycle]]
- [[Finding Or Reporting Issues]]
  - [[How to propose feature changes to PyTorch]]
- [[Pre Commit Checks]]
- [[Create a Pull Request]]
- [[Typical Pull Request Workflow]]
- [[Pull Request FAQs]]
- [[Getting Help as a Contributor]]

### Keep up with PyTorch Developments
- [[Design Discussions|Sharing design documents for discussion]]
- [[Version Compatibility Matrix|PyTorch Versions]]
