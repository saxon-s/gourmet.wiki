Welcome to the Gourmet Recipe Manager project! If you would like to contribute, the Gourment project is following the established Git [forking and branching workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow).

### <a name="workflow"></a>Workflow Steps
The following is a step-by-step example of the workflow:

1. [Fork](#fork) the Gourmet GitHub repository
1. [Clone](#clone) the forked repo to your local system
1. Add a [Git remote](#remote) path for Gourmet repo to the local repo
1. Create a new local [branch](#branch) in which to make code changes
1. Make your changes and [Stage](#stage) your changes on the topic branch
1. [Commit](#commit) the changes to the topic branch
1. [Push](#push) the topic branch to your forked repo
1. Open a [Pull Request](#pull-request) from the new topic branch on your forked repo to the Gourmet repo
1. [Clean-up](#clean-up) after your pull request is merged into Gourmet repo

### Get Involved
You are also welcome to join our [Gourmet Recipe Manager team](https://launchpad.net/~gourmet) on Launchpad and in particular to subscribe to our mailing list there.

Our introductory material to the source code is currently rather sparse, but you still might want to check out the [Development](Development) wiki article and [CODING.md](CODING.md) file for starters.

### Get to know GitHub and Git
The Gourmet project is hosted on GitHub. In order to contribute you will need a GitHub account. You can contribute to Gourmet by [submitting a issue](https://help.github.com/en/articles/creating-an-issue) and contributing code. Submitting an issue means reporting a new bug and ways to fix them or suggesting an improvement. Contributing code involves [submitting a pull request](https://help.github.com/en/articles/creating-a-pull-request-from-a-fork) with your corrections and improvements.

When working with GitHub, you should know how to use [Git](https://git-scm.com/) and GitHub. If you don't have any previous experience with GitHub, you might want to take a look at the [Introduction to GitHub](https://lab.github.com/githubtraining/introduction-to-github) and the workshop/tutorial [Don't be Afraid to Commit](https://dont-be-afraid-to-commit.readthedocs.io/en/latest/#).

### Pick an Issue
It’s usually best to start by fixing a bug that is either annoying you or you’ve found reported on Gourmet's GitHub [issues](https://github.com/saxon-s/gourmet/issues) site. Raise a new issue or post a comment on an existing issue expressing your intent to work on the issue. This is to make sure that nobody else is already working on it.

If you’re looking for a place to start, why not check out our list of issues tagged as ['easy'](https://github.com/thinkle/gourmet/issues?labels=easy&page=1&state=open)? These indicate that the issue can be addressed by someone new to the project.

Now that you have picked an issue:
1. Reproduce the issue on your system.
1. Take time to understand the [project structure](), code operation and the root cause of the problem. Post questions regarding the code or the issue to the [Gourmet mailing list](mailto:gourmet@lists.launchpad.net) or to the issue itself.
1. Fix the issue so that it will work for all cases and not specifically for the issue you have encountered.
1. Stick to [PEP 8](http://www.python.org/dev/peps/pep-0008/) conventions for your code changes. Resist the temptation to change the formatting of the code you did not touch. Run [pep8radius](https://pypi.org/project/pep8radius/) to clean only the parts of the files which you have touched since the last commit, a previous commit or (the merge-base of) a branch. Fixing the entire project of PEP8 infractions (“PEP8 storms”) can lead to merge conflicts, add noise to merges / pull requests and break (git) blame.
1. Test the issue for all cases and as needed update the unit tests.

We kindly ask you to stick to a ***one issue = one commit = one pull request*** policy whenever possible.

Ensure that you only fix the thing you’re working on. Do not be tempted to fix some other things or add new functionality that you see along the way, including formatting issues, as your PR may be rejected.

### Commit a change
When you are ready to commit:
1. Update the issue with the details of the fix and provide test evidence where possible.
1. Write a commit message that is expressive and specific of what the fix is. The subject line of a Git commit message and pull request should be written in the present tense, imperative mood. Refer to: [How to write a Git commit message](https://chris.beams.io/posts/git-commit/) and the sample [Git Commit Template](https://github.com/thinkle/gourmet/wiki/git-commit-template).
1. Add the issue number on the last line of the Git commit message or pull request description. Thereby, the issue will [automatically be closed](https://help.github.com/en/articles/closing-issues-using-keywords) when the commit is accepted and merged. For example, to close an issue numbered 123, you should use the phrase "Fixes: #123" on the last line in your Git commit message or pull request description.

### Contribution Suggestions
The following are a list of topics that currently need attention:
* Pressing Issues:
  * [Ubuntu Printing](https://github.com/thinkle/gourmet/issues/909).
  * [Windows Printing](https://github.com/thinkle/gourmet/issues/708).
  * [Release a Mac version](https://github.com/thinkle/gourmet/issues/704).
* Migration:
  * [Migrate to Python 3](https://github.com/thinkle/gourmet/issues/697)
  * [Migrate from PyGTK to PyGObject and GTK+3](https://github.com/thinkle/gourmet/issues/696)
  * [Upgrade BeautifulSoup dependency to version 4](https://github.com/thinkle/gourmet/issues/707)
* Code Cleanup:
  * Using [SQLAlchemy's ORM](https://github.com/thinkle/gourmet/issues/712) - Bernhard Reiter started refactoring the code into a cleaner ORM/MVC based architecture on the `develop` branch, however this development has unfortunately stalled. It reqires a really big effort to untangle the existing logic while still keeping Gourmet functional. Basically a refactor of pretty much the entire codebase.
  * Parts of Gourmet's source code are about ten years old, and technologies have evolved since development started. Hence, there are some things that were implemented differently back then and could be greatly simplified by using modern technologies available in the present-day versions of the toolkits used by Gourmet (such as Gtk components as in [gourmet/gtk_extras/dialog_extras.py](../blob/master/gourmet/gtk_extras/dialog_extras.py), database backends, etc).
  * There are still large portions of commented-out code where something already got replaced by something else, or python modules that aren't actually imported anywhere else anymore (example: [3daaba2db](../commit/3daaba2dbb865272cb5b1b96d14eca3fe5deeaf7)).
  * Remove old logo images, file duplicates, obsolete plugins, etc.
  * Clean up files names which currently are a mixture of camelCaps and under\_scores, plus some rather obscure abbreviations.
  * Use pyflakes, pylint or pychecker etc. to detect unnecessary imports etc. It is recommended to use PyCharm IDE or the Eclipse IDE with PyDev to provide inline pylint checks!
  * Use [CloneDigger](http://clonedigger.sourceforge.net/) to find duplicate code and remove redundancies.
* Automated and Unit Tests:
  * Automated tests being the recognized cure for regressions, we could really use some automated testing. Some related effort has been spread across the code, but the goal should really be tests that cover pretty much all functionality, and that are run regularly (particularly before releasing) to check if anything is broken (see the [TESTS](../blob/master/TESTS) file). We should use some standard Python (and PyGTK) unit test framework to implement this.
  * One of the main issues with the current code is that a lot of it is very intertwined (circular imports, lots of classes constructed with the entired recipe database as an argument, etc). Attempts have been made to implement a couple of unit tests to test single features (which, as the name implies, are supposed to act on "units of work") -- e.g. some website importers. That's currently not easy at all, as there is a need to initialize and pass either a dummy database, or replace some classes they would normally depend on with dummy classes. So we need more "atomic" classes before being able to write proper tests.
* Documentation:
  * We could also use some more documentation, both for users and for developers (i.e. by adding comments to the source code).
  * We'd like to turn our current [web page](http://thinkle.github.com/gourmet/) into an actual web _site_. To work on the web site, just fork our repo and check out the gh-pages branch.
  * It should retain most of the current visual elements (icon, color scheme, Lobster font) but use [Jekyll](https://help.github.com/articles/using-jekyll-with-pages) (or maybe the [Octopress](http://octopress.org/) framwork for Jekyll; and maybe [Disqus](http://disqus.com/) for comments) to provide a news blog into which we'll then feed our old news items back from sourceforge times, and that we're going to use for future announcements (e.g. for releases).
  * What about a download with e.g. a [Download for Ubuntu](https://wiki.ubuntu.com/SoftwareCenter/AppPromotion) button?
  * A "Star on GitHub" button (like http://docs.python-requests.org/en/latest/ has) would be nice.
  * Some way to donate would be also nice (PayPal, gittip.com, Flattr,...?)
* Bug Triaging:
  * We have over [200 open issues](https://github.com/thinkle/gourmet/issues), and some of them are a couple of years old and have already been fixed. Some help in tagging, commenting, and ideally closing bugs is very welcome! (Note that to close a bug, you should really be sure it's okay to do so because you have tested Gourmet to work under the same conditions the bug reporter did.)

Make sure to also check out our upcoming [milestones](https://github.com/thinkle/gourmet/milestones)

More nifty ideas can be found via the [gsoc-idea label](https://github.com/thinkle/gourmet/issues?labels=gsoc-idea&page=1&state=open).

# Fork-and-Branch Workflow

### <a name="fork"></a>Forking a Repository
A [fork](https://help.github.com/en/articles/fork-a-repo) is a copy of a repository. Forking a repository allows you to freely experiment with changes without affecting the original project. To fork the Gourmet project, sign into your GitHub account (you will need to [create a GitHub account](https://help.github.com/en/articles/signing-up-for-a-new-github-account) if you don’t already have one), go to the [Gourmet GitHub repository](https://github.com/thinkle/gourmet). Click on the **Fork** button in the header (top-right corner) of the Gourmet repository or click this [link](https://github.com/thinkle/gourmet/fork).

Your own copy of the Gourmet repository is now in your GitHub account: ```https://github.com/<username>/gourmet/```

Where: ```<username>``` is *your* GitHub username.

[Return to Workflow Steps](#workflow)

### <a name="clone"></a>Making a Local Clone

The following steps assume you have [installed Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) and [setup Git](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup) on your local computer and are using Git from the command-line. 

On your local computer, open a terminal/shell and clone your forked copy of the Gourmet repository by typing the following:
```
$ cd <project_location>
$ git clone git@github.com:<username>/gourmet.git
```
Where: ```<project_location>``` is the path to the directory where the repository will be located.

You will now have a local copy of your forked version in a directory named ```gourment```.

If you want to clone your repository into a different directory, you can specify the new directory name as an additional argument:
```
$ git clone git@github.com:<username>/gourmet.git <repo_name>
```
Where: ```<repo_name>``` is the name of the taget directory.

Change into that project directory:
```
$ cd <repo_name>
```
[Return to Workflow Steps](#workflow)

### <a name="remote"></a>Adding a Remote Repository

[Return to Workflow Steps](#workflow)

### <a name="branch"></a>Creating a Topic Branch

[topic branch](https://github.com/thinkle/gourmet/wiki/topic-branch)
[Return to Workflow Steps](#workflow)

### <a name="stage"></a>Staging your changes

[Return to Workflow Steps](#workflow)

### <a name="commit"></a>Committing Changes 

[Return to Workflow Steps](#workflow)

### <a name="push"></a>Pushing Changes

[Return to Workflow Steps](#workflow)

### <a name="pull-request"></a>Opening a Pull Request

[Return to Workflow Steps](#workflow)

### <a name="clean-up"></a>Cleaning-up After a Merged Pull Request

[Return to Workflow Steps](#workflow)
