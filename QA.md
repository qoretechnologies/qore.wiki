# QA
## Module repositories
* the main (technical) reason for having modules in separate repositories is that they have their own dependencies on third-party libraries (e.g. [qore](https://github.com/qorelanguage/qore) itself does not require oracle client needed by [qorelanguage/module-oracle](https://github.com/qorelanguage/module-oracle))

## Issue tracking
* all issues for qore and its modules are [tracked in the qore repository](https://github.com/qorelanguage/qore/issues)
* prefix the title of the issue with the name of the module followed by a colon and a space (e.g. "module-xml: name of the issue")
* use `qorelanguage/qore#id` when referring to an issue in a comment or a pull request in another repository
* for bugs, state in the issue description the version (git hash) of qore used to reproduce the bug (`qore --version`)
* when closing an issue, always add a resolution label such as fixed, wontfix, cannotreproduce, etc.
* milestones are used for planning releases

## Git branching model
* we are using [gitflow](http://nvie.com/posts/a-successful-git-branching-model/) with customized naming conventions
* all development needs to go through review using pull requests - pushes to `master` and `develop` are forbidden (and in the future hopefully refused by GitHub)
* branch naming conventions
  * `hotfix/issue-id_short-name` are branched off from `master`
  * `feature/feature-name` are branched off from `develop`
  * `bugfix/issue-id_short-name` are branched off from `develop` (these behave the same way as `feature` branches defined by gitflow but are used for issues with the 'bug' label)
  * the `_short-name` suffix is optional

## Code requirements
* for bugfixes, always try to start with writing a test that reproduces the bug
* follow our code style (TODO link)
* when dealing with legacy code that does not yet use the new code style:
  * do NOT mix functional and formatting changes in bug fixes - just adjust the code style of the bug fix to whatever the file currently uses (and optionally fix the formatting in a feature branch afterwards) - refactoring distracts the reviewer but the focus should be kept on the bug itself
  * mixing functional and formatting changes on a feature branch is OK, but try to do it in separate commits
  * whitespace changes are allowed anytime - this exception has two reasons:
    * most of our editors are configured so that they remove trailing spaces automatically on save
    * it is possible to ignore whitespaces when doing code review ([GitHub's `w=1` parameter](https://github.com/blog/967-github-secrets#whitespace))
* update release notes
* update documentation

## Reviewer's 'checklist'
* check that the code follows our code style
* check that the documentation/comments are in sync with the code
* check that release notes have been updated
* check that the change is covered by tests, especially on a bugfix/hotfix branch
* check that the destination branch is `develop`
* check that the change has been verified by Jenkins
* also, don't forget to review the actual code

## Release process
T.B.D.
