Welcome to the hledger-mode wiki!

## Installation

### Instructions for Spacemacs:

First, install the cli tool hledger. [Instructions.](http://hledger.org/download.html)

To install hledger-mode in spacemacs, add it to your list of packages under

       dotspacemacs-additional-packages '(hledger-mode)

Be sure that you have the melpa package directory available.  That goes in user-init.

    (defun dotspacemacs/user-init ()
    (add-to-list 'package-archives
                 '("melpa" . "https://melpa.org/packages/"))
    (package-initialize)