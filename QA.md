# Module repositories
* the main (technical) reason for having modules in separate repositories is that they have their own dependencies on third-party libraries (e.g. [qore](https://github.com/qorelanguage/qore) itself does not require oracle client needed by [qorelanguage/module-oracle](https://github.com/qorelanguage/module-oracle))

# Issue tracking
* all issues for qore and its modules are [tracked in the qore repository](https://github.com/qorelanguage/qore/issues)
* prefix the title of the issue with the name of the module followed by a colon and a space (e.g. "module-xml: name of the issue")
* use `qorelanguage/qore#id` when referring to an issue in a comment or a pull request in another repository
* for bugs, state in the issue description the version (git hash) of qore used to reproduce the bug (`qore --version`)
* add appropriate label ('feature' or 'bug', sometimes 'documentation' or 'build')
* the 'invisible' label is used for issues (mainly bugs) that were introduced in unreleased code and thus do not need to be mentioned in the release notes
* milestones are used for planning releases

# Git branching model
* we are using [gitflow](http://nvie.com/posts/a-successful-git-branching-model/) with customized naming conventions
* all development needs to go through review using pull requests - pushes to `master` and `develop` are forbidden
* branch naming conventions
  * `hotfix/issue-id_short-name` are branched off from a release branch (e.g. `0.8.11.1`)
  * `feature/issue-id_feature-name` are branched off from `develop` (used for issues with the 'feature' label)
  * `bugfix/issue-id_short-name` are branched off from `develop` (for issues with the 'bug' label)
* exceptions:
  * sometimes more than one issue is addressed by a pull request - in that case the branch name can contain more than on issue number; issues must be interrelated to include in the same pull request; use separate pull requests where possible
  * in rare occasions, e.g. fixing typos, minor changes in a build script or release notes, changes to vim configuration etc., it is not worth creating an issue. In that case, the name of the branch does not contain the issue id.

# Code requirements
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

# Reviewer's 'checklist'
* check that the code follows our code style
* check that the documentation/comments are in sync with the code
* check that release notes have been updated, unless the issue is labeled 'invisible'
* check that the change is covered by tests, especially on a bugfix/hotfix branch
* check that the destination branch is `develop`
* check that the change has been verified by Jenkins
* also, don't forget to review the actual code
* after merging the pull request, close the issue and add a resolution label such as fixed, wontfix, cannotreproduce, etc.

# Release process
T.B.D.
