Welcome to the hledger-mode wiki!

## Introduction
Hledger mode is an emacs major mode that interacts with the plain-text accounting program [hledger](http://hledger.org).
## Wiki
I intend to use this space for everything related to the usage, design and implementation of ideas that I or other users find interesting.

## Design Notes

Writing a simple specification format for reports. All functions should care about manipulating these specifications and generating more complex specifications of reports. In the end, these specifications should be converted into report content in a buffer by running `hledger` or any other means [in case we start writing a clone in Emacs Lisp in the future, who know?]. 

Why is this important?

I think reports are very messy if we directly deal with the report content in a buffer. It is difficult to generate a slightly different report from an existing report if all you have is the report content and not the specification, e.g. re-generating the report with flat format accounts rather than tree-like account names.

## Vanilla Emacs install with MELPA
    M-x package-install hledger-mode
## Spacemacs install
[instructions](https://github.com/narendraj9/hledger-mode/wiki/Spacemacs-Instructions)


