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
