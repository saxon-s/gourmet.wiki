# Git Commit Messages

## Format
Each commit message should consists of a header, a body and a footer:

```
<header>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```
## Rules of a great Git commit message
1. Separate subject from body with a blank line
1. Try to keep subject line under 50 characters
1. Use the imperative mood and present tense in the subject
1. Start subject line with a commit type followed by a colon
1. If the commit refers to an issue, add the issue number in parenthesis (#id) to end of the subject line
1. Do not end the subject line with a period
1. Capitalize the subject and each paragraph
1. Wrap the body at 72 characters
1. Use the body to explain what and why vs. how
1. Separate the body and footer with a blank line 
1. Use the Footer to include additional information about the change such as the issues it fixes, side effects, dependencies or breaking changes

### Header
The header has a special format that includes a type, a subject and an optional issue number:

```
<type>: <subject> <(#id)>
```

#### Type
The commit type is one of the following four active verbs that describe the commit:
* Add - new functionality added, e.g. feature, test, dependency
* Chg - a change that does not affect functionality, e.g. reformat, refactor, update, optimize
* Fix - functionality fixed e.g. issue, typo
* Del - functionality deleted, e.g. feature, test, dependency
* Revert - revert a previous commit

### Revert
If the commit reverts a previous commit, it should begin with `revert: `, followed by the header of the reverted commit. In the body it should say: `This reverts commit <hash>`., where the hash is the SHA of the commit being reverted.

#### Subject
A properly formed Git commit subject line should always be able to complete the following sentence:

_If applied, this commit will ..._

The commit message is written in present tense. 

#### Issue#

#### Example Subject Lines

* Add: create Python 3 CI workflow 
* Chg: replace tabs with spaces
* Del: remove deprecated methods in recipeManager
* Fix: resolve Windows 10 import webpage issue (#915) 

### Body

Continue with a longer description a.k.a. message body:

* Add a blank line after the summary line, then write as much as you want.
* Use up to 72 characters per line for typical text for word wrap.
* Use as many characters as needed for atypical text, such as URLs, terminal output, formatted messages, quoted text, etc.
* Include any kind of notes, links, examples, etc. as you want.

The message body message should answer the following two questions:

* Why is this change necessary?
* How does this change address the issue?

### Footer

The footer is optional and should provide the following information: 
* Which issue does the commit fix? (Include issue #) 
* What side effect does the commit have?
* Is this commit a Breaking Change
* Mention the issue the commit fixes on the last line (i.e. "Fixes #123"). In that way, the corresponding issue will get closed automatically when merging the commit.

#### Example
BREAKING CHANGE: environment variables now take precedence over config files.
Fixes #123

## Information to include in commit messages
* Describe why a change is being made.
* How does it address the issue?
* What effects does the patch have?
* Do not assume the reviewer understands what the original problem was.
* Do not assume the code is self-evident/self-documenting.
* Read the commit message to see if it hints at improved code structure.
* The first commit line is the most important.
* Describe any limitations of the current code.
* Do not include patch set-specific comments

## Git Commit Template
You can set up a commit message template by using the commit.template configuration value.

To set it, configure Git to use a template file (for example, .gitmessage in your home directory), then create the template file with Vim:
```
$ git config --global commit.template ~/.gitmessage
$ vim ~/.gitmessage
```
When we run git commit without the -m message flag, the editor will open with our helpful commit template ready to go. Here’s my commit message template:
```
# Header
# If applied, this commit will ...
# [Add|Chg|Fix|Del]: [summary] (#id)

# Body
# Why is this change necessary? (Bug fix, feature, improvement?)
*
# How does the change address the issue? 
*

# Footer
# What side effects does this change have?
# Is this commit a Breaking Change?
# Which issue does the commit fix? (i.e. "Fixes #123")
* References and side effects:
  *

# Rules for a great git commit message style:
# -------------------------------------------
#  1. Separate subject from body with a blank line.
#  2. Try to keep subject line under 50 characters.
#  3. Capitalize the subject.
#  4. Use the imperative mood and present tense in the subject.
#  5. Start subject line with a commit type followed by a colon 
#  5. If the commit refers to an issue, add the issue number in 
#     parenthesis (#id) to end of the subject line.
#  6. Do not end the subject line with a period.
#  7. Capitalize the subject and each paragraph.
#  8. Wrap the body at 72 characters.
#  9. Use the body to explain what and why vs. how.
# 10. Separate the body and footer with a blank line 
# 11. Use the Footer to include additional information about the 
#     change, such as:
#     side effects, 
#     dependencies,
#     Breaking Change,
#     the issue the commit fixes.

```

## References
* [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)
* [Git commit practices your future self will thank you for](https://vickylai.com/verbose/git-commit-practices-your-future-self-will-thank-you-for/)
* [Angular vs React : text analysis of commit messages](https://medium.com/@sAbakumoff/angular-vs-react-text-analysis-of-commit-messages-1cda199f3bdb)
* [Git Commit Good Practice](https://wiki.openstack.org/wiki/GitCommitMessages#Information_in_commit_messages)
* [A Note About Git Commit Messages](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)
* [How To Write Proper Git Commit Messages](https://medium.com/@steveamaza/how-to-write-a-proper-git-commit-message-e028865e5791)
* [5 Useful Tips For A Better Commit Message](https://thoughtbot.com/blog/5-useful-tips-for-a-better-commit-message)
* [gitchangelog](https://github.com/vaab/gitchangelog)