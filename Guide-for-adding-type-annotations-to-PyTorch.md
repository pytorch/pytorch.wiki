The main goal of this page is to describe how to improve the type annotations in the PyTorch code base, to get to the point where `pyrefly` can be used to typecheck code that uses PyTorch. The tasks that need tackling are listed, and the workflow for picking up a task is described.

## Type checking with Pyrefly

Pyrefly is a static typechecker that works with Python 3.
To use it, install the following dependencies:

```bash
# Install dependencies (note: use pip - conda likely won't work, see https://github.com/pytorch/pytorch/issues/39192)
lintrunner init 

# Run type checker in the pytorch/ directory (after `setup.py develop`)
pyrefly check
```

## What we're aiming for

1. Complete type annotations for the whole code base, and shipping those in a
   PEP 561 compatible manner - adding a `py.typed` file so the installed package
   supports typechecking.
2. Inline type annotations for all Python code where possible, _except_ if
   there are too many overloads for functions/methods - in that case a stub
   file should be preferred (what's too many is a bit of a judgement call,
   suggested is three per function is a reasonable threshold). Another reason we may
   have to stay with stub files is if there's a mypy or code limitation (see
   for example [gh-35566](https://github.com/pytorch/pytorch/issues/35566) about `nn.Module`).
3. Stub files for the extension modules (e.g. `torch._C`).
4. Good type annotation test coverage, by using `check_untyped_defs=True` for
   the test suite (or adding type annotations to tests).


## Pyrefly Vs. MyPy
 
### Type System

Both tools implement Python's type system based on PEP 484 and subsequent typing PEPs, but there are subtle differences in
their type inference algorithms and error reporting. Pyrefly aims for compatibility with Mypy's type checking semantics, but
some edge cases may behave differently. The https://pyrefly.org/en/docs/migrating-from-mypy/ provides additional information
about these differences.

### Configuration

Mypy uses mypy.ini, setup.cfg, or pyproject.toml for configuration, in PyTorch, Pyrefly uses a pyrefly.toml as a single configuration file responsible for type checking the entire project.

### Error Suppressions

While Mypy uses # type: ignore comments, Pyrefly supports both # type: ignore and its own # pyrefly: ignore syntax for more granular error suppression.

Suppressions like this one:

```bash
pyrefly: ignore [bad-return]
```

Will only silence errors with that specific error code, while 

```bash
pyrefly: ignore
```
will silence any error type on the following line.





Note that adding annotations to `caffe2/` is low-prio (it's a lot of work, and there's not much value in it), we recommend focusing on other tasks.


## How to go about improving type annotations

For issues with the current state of type annotations as well as TODO items grouped by module, see [issues for `typing`](https://github.com/pytorch/pytorch/issues?q=is%3Aopen+is%3Aissue+label%3A%22module%3A+typing%22). 

The tracking issue for making code using PyTorch type-checkable is https://github.com/pytorch/pytorch/issues/16574. 


### Setting up and checking pyrefly works

Before starting, install pyrefly, build PyTorch with `python
setup.py develop`, and run `pyrefly` in the root of the repo. This should give
output like:

```
Success: no issues found in 969 source files
```

In `pyrefly.toml` there's a long list of configuration options for specific modules or files. If you remove one and re-run
`pyrefly check`, then errors should appear.


Stub files (i.e. `.pyi` files), if they exist for the `.py` files you're working on, need to be moved to inline annotations first. When you move the types inline, that will "turn on type checking"; if the file is not ignored already and running pyrefly shows new errors, add the file to the `project-excludes` entry for it in `pyrefly.toml`, and fix the type errors in a _separate_ PR.



### Type Checking Questions:
We're actively working to make typing better in PyTorch and would love to hear your feedback. Feel free to file a bug report on Github (https://github.com/facebook/pyrefly) or as a question on [discord](https://discord.gg/Cf7mFQtW7W)


### Picking a task

Once the above works, pick a task by assigning yourself to the relevant issue.


### Script to give an overview of remaining tasks

```
import os

import torch


# Assumes an in-place build to find all .pyi files
rootdir = os.path.dirname(os.path.abspath(torch.__file__))

filepaths = []
for subdir, dirs, files in os.walk(rootdir):
    for f in files:
        if f.endswith(".pyi"):
            os.path.join(subdir, f)
            filepaths.append(subdir + os.sep + f)

for filepath in sorted(filepaths):
    print("- [ ] `" + filepath[len(rootdir)-5:] + "`")


with open('mypy.ini', 'r') as f:
    lines = f.readlines()


errors_list = []
imports_list = []

for ix, line in enumerate(lines):
    if line.startswith("ignore_missing_imports"):
        if lines[ix-1].startswith("[mypy-torch."):
            imports_list.append(lines[ix-1][6:-2])
    elif line.startswith("ignore_errors"):
        errors_list.append(lines[ix-1][6:-2])


print("\n\nFiles with ignored errors:\n")
for f in sorted(errors_list):
    print("- [ ] `" + f + "`")


print("\n\nFiles with missing stub files:\n")
for f in sorted(imports_list):
    print("- [ ] `" + f + "`")
```