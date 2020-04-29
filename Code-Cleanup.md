## Step 0: Create development environment
1. Create development branch `code-clean-up`
1. Cleanup tools:
* `flake8`
* `pychecker`
* `vulture`
* `pyflakes`
* `autoflake`
* [isort](https://pypi.org/project/isort/)
* `importchecker`
* `pep8radius`
* `pygi-convert.sh`
* [Snakefood](http://furius.ca/snakefood/) - Generate dependency graphs from Python code.
  * Install Snakefood: `pip install snakefood`
  * Execute Snakefood: `sfood gourmet/ | sfood-graph | dot -Tps | ps2pdf - | xargf acroread`
* [Coverage](https://coverage.readthedocs.io/en/v4.5.x/)
  * Install coverage: `$ pip install coverage`
  * Execute coverage: `$ coverage run bin/gourmet <arg>`
  * View coverage report: `$ coverage report -m`
  * View html coverage report: `$ coverage html`
    * visit `<project directory>/htmlcov/index.html` in your browser
* [Trace](https://docs.python.org/2/library/trace.html) - The trace module allows you to trace program execution, generate annotated statement coverage listings, print caller/callee relationships and list functions executed during a program run. It can be used in another program or from the command line.
  * `python -m trace --count -C trace/ bin/gourmet <arg>`


## Step 1: Cleanup Code
1. Add a newline between the hashbang line `#!/usr/bin/env python` and the `import` statements to aid conversion scrips:
* `grep -rl '\#!\/usr\/bin\/env python' gourmet | xargs sed -i 's/\#!\/usr\/bin\/env python/\#!\/usr\/bin\/env python\n/g'`

2. Run `vulture` to detect dead code. Manually inspect code and remove dead PyGTK code.
1. Run `pyflakes` to find unused imports and undefined variables. Manually inspect code and remove unused PyGTK variables or arguments.
### Module gourmet/GourmetRecipeManager
* Commented out undefined functions `gt.gtk_enter()` and ` gt.gtk_leave()`. These functions were defined in  `GourmetThreads` and `GourmetFauxThreads` modules. They are not defined in the current `threadManager` module.
* Added `use_threads` to `from gglobals import`
### Module gourmet/reccard
* Commented out undefined functions `gt.gtk_enter()` and ` gt.gtk_leave()` in function `offer_url`
* argument `from_thread` in `offer_url` does not appear to be used and should be removed
### Module gourmet/gglobals
* The following comment should be removed as FauxThreads was removed a long time ago and `use_threads = False` by default
```
# Uncomment the below to test FauxThreads
#use_threads = False
```
1. Run `autoflake` to automatically remove unused imports and split multiple imports on one line on to multiple lines. This is help improve the conversion success of `pygi-convert.sh`
1. Run `isort` to clean up imports
1. Check/Verify the changes made (e.g. using `git diff`)
1. Run Gourmet and perform a sanity test
1. Commit changes

