## Finding Issues

The majority of open source contributions come from people scratching their own itches. However, if you don't know what you want to work on, or are just looking to get more acquainted with the project, look through the [Issue Tracker](https://github.com/pytorch/pytorch/issues?q=is%3Aissue%20state%3Aopen%20label%3Aactionable). The Issue Tracker lists open (and closed) bug reports or requests for new features. Issues that are confirmed by other contributors tend to be better to investigate. Every triaged issue contains [PyTorch AutoLabel Bot | labels] that provide more information about the reported problem.

- The ["actionable"](https://github.com/pytorch/pytorch/issues?q=is%3Aissue%20state%3Aopen%20label%3Aactionable) label denotes issues that have a solution identified but not yet implemented. ONLY issues with this label are guaranteed that a maintainer will review the corresponding PR, as a new contributor, you should not send a PR for any issue without this label.

- The ["good first issue"](https://github.com/pytorch/pytorch/labels/good%20first%20issue) label indicates issues that should feel approachable to fix, and typically don't need wide-ranging changes in the codebase (feel free to leave a comment if you think the classification no longer applies).

If you decide to help out, please leave a comment in the issue thread to start a conversation with us.

## Create a new issue
Before filing a new issue, check if the problem has already been reported on the tracker. This will help you come up to speed on the latest state of the issue, and you might find a solution if it has been resolved! 

## Reporting accuracy problems

If your issue involves numerical differences — between PyTorch and another framework, between devices (CPU vs CUDA vs MPS), or between eager mode and `torch.compile` — please read the [Numerical Accuracy](https://docs.pytorch.org/docs/stable/notes/numerical_accuracy.html) and [Reproducibility](https://docs.pytorch.org/docs/stable/notes/randomness.html) notes first.

There are two kinds of accuracy problems:

- **Incorrect results**: The output is demonstrably wrong (e.g., NaNs, training diverges, violates mathematical properties). Please explain what the correct result should be and why.
- **Results differ from a reference**: The output differs from another implementation, device, or execution mode. Small floating-point differences are expected and not necessarily bugs. Please explain why the difference matters — for example, that it exceeds documented tolerances or causes a downstream failure.

Note that certain inputs can result in undefined behavior — such as casting non-representable values (e.g., Inf and NaN) to integer types, or signed integer overflow. Results of these operations are unpredictable and may vary across devices, dtypes, or versions. Differences arising from undefined behavior are not bugs.

### Use issue templates
If you don't see your bug/feature already reported, please open a [new issue](https://github.com/pytorch/pytorch/issues/new/choose). Choose a template that closely matches your proposal. Each template contains instructions and questions that make it easier for maintainers to review and triage.

### Tag module owners
You can tag the module maintainers if you think the issue should be brought to their attention. Use the [CODEOWNERS](https://github.com/pytorch/pytorch/blob/main/CODEOWNERS) and the [Maintainers List](https://pytorch.org/docs/master/community/persons_of_interest.html) to know who should be tagged for specific areas.

Once an issue is raised, someone from the PyTorch Triaging team will take a look, check for validity, and assign appropriate labels. PyTorch maintainers review new issues almost daily.


## Do I have to ask before working on an issue?

<!-- Source: https://github.com/pytorch/pytorch/wiki/%5BDraft%5D-The-PyTorch-Contribution-Process#contributing-faq -->

No, but make sure it is "actionable" and leave a note on the issue when working on it so others are aware. 

We don't "lock" issues and only allow a single person to work 
on them. Even if an issue is assigned you are free to work on it and submit a 
pull request for it. If there are multiple pull requests addressing the same 
issue then the one that is the highest quality (or that came first, if multiple 
have the same quality) will be accepted. 


## Read More
- [Proposing Larger Feature Changes](How-to-propose-feature-changes-to-PyTorch)

