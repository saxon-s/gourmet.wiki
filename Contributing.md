If you would like to contribute, the Gourment project is following the established Git [forking and branching workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow).

### <a name="workflow"></a>Workflow Step
The following is a step-by-step example of the workflow:

[Create](#create)
[Remote](#remote)
[Stage](#stage)
[Commit](#commit)
[Push](#push)
[Pull Request](#pull-request)
[Clean-up](#clean-up)


1. [Fork](https://github.com/saxon-s/gourmet/fork) the Gourmet GitHub repository
1. [Clone](#clone) the forked repo to your local system
1. Add a [Git remote](https://github.com/saxon-s/gourmet/wiki/Fork-and-Branch#remote) path for Gourmet repo to the local repo
1. [Create](https://github.com/saxon-s/gourmet/wiki/Fork-and-Branch#branch) a new local [topic branch](https://github.com/saxon-s/gourmet/wiki/topic-branch) in which to make code changes
1. Make your changes and [stage](https://github.com/saxon-s/gourmet/wiki/Fork-and-Branch#stage) your changes on the topic branch
1. [Commit](https://github.com/saxon-s/gourmet/wiki/Fork-and-Branch#commit) the changes to the topic branch
1. [Push](https://github.com/saxon-s/gourmet/wiki/Fork-and-Branch#push) the topic branch to your forked repo
1. Open a [Pull Request](https://github.com/saxon-s/gourmet/wiki/Fork-and-Branch#pull-request) from the new topic branch on your forked repo to the Gourmet repo
1. [Clean-up](https://github.com/saxon-s/gourmet/wiki/Fork-and-Branch#clean-up) after your pull request is merged into Gourmet repo

You are also welcome to join our [Gourmet Recipe Manager team](https://launchpad.net/~gourmet) on Launchpad and in particular to subscribe to our mailing list there.

It’s usually best to start by fixing a bug that is either annoying you or you’ve found on the Gourmet project’s issue tracker. Review the reported Gourmet [issues](https://github.com/saxon-s/gourmet/issues) on Github. Pick an issue or topic to work on. Post a comment on the issue expressing your intent to work on the issue and to make sure that nobody else is already working on it.

If you’re looking for a place to start, some Gourmet issues are labelled with [help wanted](https://github.com/thinkle/gourmet/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) or [good first issue](https://github.com/thinkle/gourmet/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) to indicate that these issues can be addressed by someone new to the project.

Now that you have picked an issue, reproduce it on your version. Once you have reproduced it, read the code to work out where the problem is. Once you’ve found the code problem, you can move on to fixing it.

We kindly ask you to stick to a *one issue = one commit = one pull request* policy whenever possible.

Ensure that you only fix the thing you’re working on. Do not be tempted to fix some other things that you see along the way, including formatting issues, as your PR will probably be rejected.
 
When you are ready to commit, the subject line of a Git commit message and pull request should be written in the present tense, imperative mood and should be expressive and specific of what the fix is. Refer to: [How to write a Git commit message](https://chris.beams.io/posts/git-commit/).

Issues can [automatically closed](https://help.github.com/en/articles/closing-issues-using-keywords) by including the issue number on the last line of your Git commit message or pull request description. For example, to close an issue numbered 123, you should use the phrase "Fixes: #123" on the last line in your Git commit message pull request description. Once the branch is merged into the default branch, the issue will automatically be closed.

Our introductory material to the source code is currently rather sparse, but you still might want to check out the [Development](Development) wiki article and [CODING.md](CODING.md) file for starters.

To get started, why not check out our [list of bugs tagged 'easy'](https://github.com/thinkle/gourmet/issues?labels=easy&page=1&state=open)?

Currently, our most pressing issues are:
* [Ubuntu Printing](https://github.com/thinkle/gourmet/issues/909).
* [Windows Printing](https://github.com/thinkle/gourmet/issues/708).
* [Release a mac version](https://github.com/thinkle/gourmet/issues/704).
* Code cleanup.
 * This includes using [SQLAlchemy's ORM](https://github.com/thinkle/gourmet/issues/712), which is an ongoing effort in the `develop` branch, and scheduled for release with version 0.18.0.
 * Parts of Gourmet's source code are about ten years old, and technologies have evolved since development started. Hence, there are some things that were implemented differently back then and could be greatly simplified by using modern technologies available in the present-day versions of the toolkits used by Gourmet (such as Gtk components as in [gourmet/gtk_extras/dialog_extras.py](../blob/master/gourmet/gtk_extras/dialog_extras.py), database backends, etc).
 * Also, there are still large portions of commented-out code where something already got replaced by something else,
 * or python modules that aren't actually imported anywhere else anymore (example: [3daaba2db](../commit/3daaba2dbb865272cb5b1b96d14eca3fe5deeaf7)).
 * Remove old logo images, file duplicates, obsolete plugins, etc.
 * Clean up files names which currently are a mixture of camelCaps and under\_scores, plus some rather obscure abbreviations.
 * Use pyflakes, pylint or pychecker etc. to detect unnecessary imports etc. I find it _very_ useful to use e.g. the Eclipse IDE with PyDev which features inline pylint checks!
 * Stick to [PEP 8](http://www.python.org/dev/peps/pep-0008/) conventions, e.g. by running [autopep8](https://pypi.python.org/pypi/autopep8/) on existing code.
 * Use [CloneDigger](http://clonedigger.sourceforge.net/) to find duplicate code and remove redundancies.
* Write tests. Being the recognized cure for regressions, we could really use some automated testing. There seem to be have been some related efforts spread across the code, but the goal should really be tests that cover pretty much all functionality, and that are run regularly (particularly before releasing) to check if anything is broken (see the [TESTS](../blob/master/TESTS) file). We should use some standard Python (and PyGTK) unit test framework to implement this.
  * One of the main issues with the current code is that a lot of it is very intertwined (circular imports, lots of classes constructed with the entired recipe database as an argument, etc). I've tried to implement a couple of unit tests to test single features (which, as the name says, are supposed to act on "units of work") -- e.g. some website importers. That's currently not easy at all, as I need to initialize and pass either a dummy database, or replace some classes they would normally depend on with dummy classes. So we need more "atomic" classes before being able to write proper tests.
* We could also use some more documentation, both for users and for developers (i.e. by adding comments to the source code).
* We'd like to turn our current [web page](http://thinkle.github.com/gourmet/) into an actual web _site_. To work on the web site, just fork our repo and check out the gh-pages branch.
 * It should retain most of the current visual elements (icon, color scheme, Lobster font)
 * but use [Jekyll](https://help.github.com/articles/using-jekyll-with-pages) (or maybe the [Octopress](http://octopress.org/) framwork for Jekyll; and maybe [Disqus](http://disqus.com/) for comments) to provide a news blog into which we'll then feed our old news items back from sourceforge times, and that we're going to use for future announcements (e.g. for releases).
 * What about a download with e.g. a [Download for Ubuntu](https://wiki.ubuntu.com/SoftwareCenter/AppPromotion) button?
 * A "Star on GitHub" button (like http://docs.python-requests.org/en/latest/ has) would be nice.
 * Some way to donate would be also nice (PayPal, gittip.com, Flattr,...?)
* Bug triaging. We have about [200 open issues](https://github.com/thinkle/gourmet/issues), and some of them are a couple of years old and have already been fixed. Some help in tagging, commenting, and ideally closing bugs is very welcome! (Note that to close a bug, you should really be sure it's okay to do so because you have tested Gourmet to work under the same conditions the bug reporter did.)

Make sure to also check out our upcoming [milestones](https://github.com/thinkle/gourmet/milestones)

More nifty ideas can be found via the [gsoc-idea label](https://github.com/thinkle/gourmet/issues?labels=gsoc-idea&page=1&state=open).

# Fork-and-Branch Workflow

### <a name="fork"></a>Forking a Repository


[Return to Workflow Steps](#workflow)

### <a name="clone"></a>Making a Local Clone

[Return to Workflow Steps](#workflow)

### <a name="remote"></a>Adding a Remote Repository

[Return to Workflow Steps](#workflow)

### <a name="branch"></a>Creating a Topic Branch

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
