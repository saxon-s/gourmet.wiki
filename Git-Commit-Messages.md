# Git Commit Messages

## Git Commit Message Format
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
1. Limit the subject line to 50 characters
1. Capitalize the subject line
1. Do not end the subject line with a period
1. Use the imperative mood in the subject line
1. Start subject line with a commit type 
1. Wrap the body at 72 characters
1. Use the body to explain what and why vs. how
1. Separate the body and footer with a blank line 
1. Use the Footer to include additional information about the change such as the issues it fixes, side effects, dependencies or breaking changes

### Header
The header has a special format that includes a type and a subject:

```
<type>: <subject> <(issue id#)>
```

#### Type
The commit type is one of the following four active verbs that describe the commit:
* Add - new functionality added, e.g. feature, test, dependency
* Chg - a change that does not affect functionality, e.g. reformat, refactor, update, optimize
* Fix - functionality fixed e.g. issue, typo
* Del - functionality deleted, e.g. feature, test, dependency

#### Subject
A properly formed Git commit subject line should always be able to complete the following sentence:

_If applied, this commit will ..._

#### Issue ID#

#### Example Subject Lines

* Add: 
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

The footer should provide information on the following: 
* Side effects
* Fixes issue #
* BREAKING CHANGE


A footer MAY be provided one blank line after the body (or after the description if body is missing). The footer SHOULD contain additional issue references about the code changes (such as the issues it fixes, e.g.,Fixes #13).
Breaking changes MUST be indicated at the very beginning of the footer or body section of a commit. A breaking change MUST consist of the uppercase text BREAKING CHANGE, followed by a colon and a space.
A description MUST be provided after the BREAKING CHANGE:, describing what has changed about the API, e.g., BREAKING CHANGE: environment variables now take precedence over config files.
The footer MUST only contain BREAKING CHANGE, external links, issue references, and other meta-information.
Types other than feat and fix MAY be used in your commit messages.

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

git config --global commit.template ~/.gitmessage
vim ~/.gitmessage
When we run git commit without the -m message flag, the editor will open with our helpful commit template ready to go. Here’s my commit message template:
```
# Header
# If applied, this commit will...
# [Add|Chg|Fix|Del]: [summary]

# Body
# Why is this change necessary? (Bug fix, feature, improvement?)
*
# How does the change address the issue? 
*

# Footer
# What side effects does this change have?
*
```

## References
* [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)
* [Git commit practices your future self will thank you for](https://vickylai.com/verbose/git-commit-practices-your-future-self-will-thank-you-for/)
* [Angular vs React : text analysis of commit messages](https://medium.com/@sAbakumoff/angular-vs-react-text-analysis-of-commit-messages-1cda199f3bdb)
* [Git Commit Good Practice](https://wiki.openstack.org/wiki/GitCommitMessages#Information_in_commit_messages)
* [A Note About Git Commit Messages](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)
* [gitchangelog](https://github.com/vaab/gitchangelog)