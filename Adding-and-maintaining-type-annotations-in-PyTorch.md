## Type annotations

Python is not a strictly typed language but in 2015, Python 3.5 introduced the idea of type annotations, optional annotations describing the types of variables or function parameters, and in the last five years they have become almost essential for disciplined development.

PyTorch was originally written in 2016 and didn't start to introduce typing until around 2020, so some areas of the code base have more and more accurate typing than others. This page is intended as a guide for developers who are either writing new code within PyTorch, or want to add or refine annotations in existing code.

https://typing.python.org/en/latest/reference/best_practices.html

https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html


## Use general types for function parameters and specific types for returns.

## Avoid `Any` and `object` unless forced to.

## What we can do in code

* Add a declaration
* Fix the incoming types
* Assertions
* `typing.TypeIs`/`typing.TypeGuard`
* `typing.Protocol`
* `type: ignore` annotations
* `typing.cast`


## Chameleon `Union`s

## Callables

## Decorators

## Scalar tensors