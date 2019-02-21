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
<type>: <subject>
```

If applied, this commit will <subject line>

#### Type
The commit type is one of the following four active verbs that describe the commit:
* Add - new functionality added, e.g. feature, test, dependency
* Chg - a change that does not affect functionality, e.g. reformat, refactor, update, optimize
* Fix - functionality fixed e.g. issue, typo
* Del - functionality deleted, e.g. feature, test, dependency

### Body

Continue with a longer description a.k.a. message body:

* Add a blank line after the summary line, then write as much as you want.
* Use up to 72 characters per line for typical text for word wrap.
* Use as many characters as needed for atypical text, such as URLs, terminal output, formatted messages, etc.
* Include any kind of notes, links, examples, etc. as you want.

### Footer
* Side effects
* Fixes issue #
* BREAKING CHANGE


A footer MAY be provided one blank line after the body (or after the description if body is missing). The footer SHOULD contain additional issue references about the code changes (such as the issues it fixes, e.g.,Fixes #13).
Breaking changes MUST be indicated at the very beginning of the footer or body section of a commit. A breaking change MUST consist of the uppercase text BREAKING CHANGE, followed by a colon and a space.
A description MUST be provided after the BREAKING CHANGE:, describing what has changed about the API, e.g., BREAKING CHANGE: environment variables now take precedence over config files.
The footer MUST only contain BREAKING CHANGE, external links, issue references, and other meta-information.
Types other than feat and fix MAY be used in your commit messages.
