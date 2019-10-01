Welcome to the Gourmet Revival wiki!

Call for more Gourmet developers and maintainers [(#897)](https://github.com/thinkle/gourmet/issues/897)

# Modernization
## PyGObject + GTK+ 3 Migration
PyGTK will be phased out with the transition to GTK+ version 3 and be replaced with PyGObject, which uses GObject Introspection to generate bindings for Python and other languages on the fly. This is expected to eliminate the delay between GTK updates and corresponding language binding updates, as well as reduce maintenance burden on the developers

PyGObject provides a wrapper for use in Python programs when accessing GObject libraries. GObject is an object system used by GTK+, GLib, GObject, GIO, GStreamer and other libraries.

* Migrate from PyGTK to PyGObject and GTK+3 ([#696](https://github.com/thinkle/gourmet/issues/696))
* [Migrating from GTK+ 2.x to GTK+ 3](https://developer.gnome.org/gtk3/stable/gtk-migrating-2-to-3.html)
* [Some notes on porting from PyGTK to PyGObject](http://dumbmatter.com/2012/02/some-notes-on-porting-from-pygtk-to-pygobject/)
* [PyGObject](https://wiki.gnome.org/Projects/PyGObject)
* [PyGObject Introspection Porting](https://wiki.gnome.org/action/show/Projects/PyGObject/IntrospectionPorting?action=show&redirect=PyGObject%2FIntrospectionPorting)
* [The Python GTK+ 3 Tutorial](https://python-gtk-3-tutorial.readthedocs.io/en/latest/index.html)
* [GSettings](https://developer.gnome.org/gio/stable/GSettings.html)
* [PyGObject](https://pygobject.readthedocs.io/en/latest/)
* Use [cairo](http://pygobject.readthedocs.io/en/latest/guide/cairo_integration.html) instead of [PIL](http://www.pythonware.com/products/pil/) [(#706)](https://github.com/thinkle/gourmet/issues/706)

## Python 3 Migration
Migrate to Python 3 [(#697)](https://github.com/thinkle/gourmet/issues/697)

[The Conservative Python 3 Porting Guide](https://portingguide.readthedocs.io/en/latest/index.html)

Py2 to Py2/3 [(futurize)](http://python-future.org/futurize.html)

[Online Python 2 to 3 Converter](http://www.pythonconverter.com/)

[Cheat Sheet: Writing Python 2-3 compatible code](http://python-future.org/compatible_idioms.html?highlight=unicode)

Automated Python 2 to 3 code translation - [2to3](https://docs.python.org/2/library/2to3.html)

Supporting Python 3 - [2to3](http://python3porting.com/2to3.html)

### Migration Steps
1. Clean up obscure or confusing code
1. Expand unit test coverage
1. Use pylint to locate confusing code
1. Use '2to3' or 'futurize' to identify detailed changes  

### Finding things to change
* Use [Pylint](https://pypi.org/project/pylint/) to find Python 3 syntax incompatibilities
```
python2.7 -m pylint --py3k file.py
```
* Use futurize or 2to3 to prepare the code for Python 3 syntax

Stage 1: basic syntax revisions for Python 3

`futurize --stage1 --nonbackups --write --output-dir futurize_1 ex*_py2.py`

or

`2to3 -f print -f exec -f exception - raise`

Code will still work in Python 2.7 and simple code will work in Pyton 3

stage 2: final syntax revisions to coexist

`futurize --stage2 --nobackups --write --output-dir futurize_2 futurize_1/ex*_py2.py`

* 2to3
`2to3 --nobackup`

### Some Python 2 Syntax Changes
* octal literals: `043` --> `0o43`
* print:
`print 'text'` --> 
```
from __future__ import print_function

print('text')
```
* exec:
* except clause: `except StntaxError, s` --> `except SyntaxError as s:`
* Backtick (`): \`text\` --> `repr(text)`
* raise: `raise Error, s` --> `raise Error(s)`
* ord() function:
* os.system() function
* range
* str
* map


### Unicode
Use Unicode everywhere [(#736)](https://github.com/thinkle/gourmet/issues/736)

[Handle unicode file names](https://github.com/jdunmire/gourmet/commit/77d5165fe7df1f791f2582c82c9544878167fa78)
 fix for issue: [(#863)](https://github.com/thinkle/gourmet/issues/863)

## SQLAlchemy ORM Migration
Use SQLAlchemy ORM [(#712)](https://github.com/thinkle/gourmet/issues/712)

Use alembic for database version migrations. [(#686)](https://github.com/thinkle/gourmet/issues/686)

Use SQLAlchemy's Declarative system [(#685)]https://github.com/thinkle/gourmet/issues/685

## Printing
Printing on Ubuntu removed [(#909)](https://github.com/thinkle/gourmet/issues/909)

Printing and exporting as PDF does not work [(#906)](https://github.com/thinkle/gourmet/issues/906)

Switch printing from reportlab+poppler to cairo [(#708)](https://github.com/thinkle/gourmet/issues/708)

```
ImportError: No module named poppler
WARNING: Failed to load plugin pdf_plugin
```

## Update/Replace Deprecated Packages
### psyco
`psyco` module is not longer maintained and dead.

Resolution: Migrate to [`PyPy`](http://pypy.org/)

### gtkspell
```
ImportError: No module named gtkspell
WARNING: Failed to load plugin spellcheck
```

`gtkspell` was renamed to [`pygtkspellcheck`](https://pypi.org/project/pygtkspellcheck/).

Resolution: Change import statement `import gtkspell`in plugin file: `./gourmet/plugins/spellcheck/reccard_spellcheck_plugin.py` to [allow gtkspellcheck as an alternative to gtkspell](https://github.com/jdunmire/gourmet/commit/ca89d3386c050bfbe50272774d837fcd700f3403) fixes issue: [#860](https://github.com/thinkle/gourmet/issues/860) and [#863](https://github.com/thinkle/gourmet/issues/863)

### BeautifulSoup 4
Upgrade BeautifulSoup dependency to version 4 [(#707)](https://github.com/thinkle/gourmet/issues/707)

# Code Clean-Up
## Removed Dead, Deprecated and Experimental Code
* Remove commented-out code
* Remove any modules that are not being used any more
* Remove unused imports, variables, attributes, functions, classes and methods
* Remove experimental and debug code
* Remove old logo images, file duplicates, obsolete plugins, etc.
* Refactor the the `debug` levels, i.e. reduce the debug levels from 10 to 5
* Replace debug `print` statements with `debug` statements

## Improve Code Readability
* Clean up files names which currently are a mixture of camelCaps and under_scores, plus some rather obscure abbreviations.
* Add a [docstring](https://www.python.org/dev/peps/pep-0257/) (and [also see]( https://www.pythonforbeginners.com/basics/python-docstrings)) for each module and improve functions', classes', and methods' documentation 

## Static Analysis
* [vulture](https://pypi.org/project/vulture/) - Vulture finds unused code in Python programs.
* [pyflakes](https://pypi.org/project/pyflakes/) - A simple program which checks Python source files for errors.
* [pylint](https://www.pylint.org/) - Pylint is a Python source code analyzer which looks for programming errors, helps enforcing a coding standard and sniffs for some code smells (as defined in Martin Fowler’s Refactoring book).
* [PyChecker](https://pypi.org/project/PyChecker/)- PyChecker is a tool for finding bugs in python source code. 
* [CloneDigger](https://pypi.org/project/clonedigger/) - Clone Digger is the tool for finding software clones.
* [pep8](https://pypi.org/project/pep8/) - pep8 is a tool to check your Python code against some of the style conventions in PEP 8.
* [flake8](https://pypi.org/project/flake8/) - PEP 8 Style Guide Enforcement
* [snakefood](http://furius.ca/snakefood/) - Generate dependency graphs from Python code.


## PEP8 Update

### PEP 0008
[Naming Conventions](https://www.python.org/dev/peps/pep-0008/#naming-conventions)
* **Packages** (directories) should have short, all-lowercase names, preferably without underscores;
* **Modules** (filenames) should have short, all-lowercase names, and they may contain underscores;
* **Classes** should use the CapWords convention.

### pep8radius
[pep8radius](https://pypi.org/project/pep8radius/) - PEP8 clean only the parts of the files touched since the last commit, a previous commit or (the merge-base of) a branch.

The code should adhere to PEP8. Doing a pep8 storming of the entire project should be avoided as it has a couple negative side effects:
 
* Produces lots of merge-conflicts
* Breaks git blame
* Makes code reviews difficult

Instead, only new or modified code should be updated to pep8. Only once the Gourmet code base has been stabilized, updated, tagged and released should pep8 storming of the entire project be considered.

Andy Hayden, the author of pep8radius summarizes it's usage as - _Basically leaving the project a little better than you found it_.

### Installation:
`pip install pep8radius`

### Usage:
Suppose you've done your work off of master and are ready to commit:

```
# be somewhere in your project directory
# see the diff with pep, see the changes you've made since master
pep8radius master --diff
# make those changes
pep8radius master --diff --in-place
```

Or to clean the new lines you've commited since the last commit:

```
pep8radius --diff
pep8radius --diff --in-place
```

```
# the lines which changed since a specific commit `git diff 98f51f`
pep8radius 98f51f --diff
```

# Automated Tests
The current Gourmet automated test suite mainly consists of import/export tests, which often break with updates to code. The test suite is mainly high-level tests. The test suite is lacking in lower-level such as numeric manipulations,  conversion to/from fractions, etc

## Gourmet Test Suite

located in: `gourmet/gourmet/test`

### Test Gourmet Application

**Usage:**
`python test_gourmet.py`

### Test GUI

**Usage:**
`python test_gui.py`

## Test Frameworks
### Python Unit Test Framework
The Gourmet Test Suite is implemented using Python [unittest](https://docs.python.org/2/library/unittest.html). The Python unit testing framework, sometimes referred to as “PyUnit,” is a Python language version of JUnit, by Kent Beck and Erich Gamma. JUnit is, in turn, a Java version of Kent’s Smalltalk testing framework. Each is the de facto standard unit testing framework for its respective language.

### Pytest Framework
The [pytest](https://pypi.org/project/pytest/) framework makes it easy to write small tests, yet scales to support complex functional testing for applications and libraries.

### Dogtail Framework
The Gourmet GUI test is implemented using dogtail. [dogtail](https://pypi.org/project/dogtail/) is a GUI test tool and automation framework written in Python. It uses Accessibility (a11y) technologies to communicate with desktop applications. dogtail scripts are written in Python and executed like any other Python program. 
[dogtail](https://gitlab.com/dogtail/dogtail/tree/master) project repository is located on gitlab.

# Bug Fixes and Improvements
**Gourmet needs to appear as a human when it visits webpages** [(#885)](https://github.com/thinkle/gourmet/issues/885) - Websites assume that Gourmet is a bot and not a browser when grabbing the page and denying access on that basis.