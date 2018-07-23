# rough todo list ... work in progress ...

## Links
* [PyGObject Read The Docs](https://pygobject.readthedocs.io/en/latest/)
* [PyGObject Gitlab Project](https://gitlab.gnome.org/GNOME/pygobject/tree/master)
* [PyGObject Introspection Porting](https://wiki.gnome.org/Projects/PyGObject/IntrospectionPorting)
* [The Python for GTK+ 3 tutorial](https://python-gtk-3-tutorial.readthedocs.io/en/latest/introduction.html)
* [Python GTK+ 3 Symbol Mapping](https://lazka.github.io/pgi-docs/#Gtk-3.0)
* [Migrating from GTK+ 2.x to GTK+ 3 Guide](https://developer.gnome.org/gtk3/stable/gtk-migrating-2-to-3.html)

## Step 0: Create development environment
1. Create development branch `pygobject`
1. Dependencies
* Execute:
* `sudo apt install python-gi python-gi-cairo python3-gi python3-gi-cairo gir1.2-gtk-3.0`
3. Tools used:
* `vulture`
* `pyflakes`
* `autoflake`
* `isort`
* `pep8radius`
* `pygi-convert.sh`

## Step 1: Clean-up Code
1. Ensure there is a newline after the shebang line `#!/usr/bin/env python`
* `grep -rl '\#!\/usr\/bin\/env python' gourmet | xargs sed -i 's/\#!\/usr\/bin\/env python/\#!\/usr\/bin\/env python\n/g'`
2. Run `vulture` to detect dead code. Manually inspect code and remove dead code as needed.
1. Run `pyflakes` to find unused imports and undefined variable. Manually inspect code and remove unused variables.
### Module gourmet/GourmetRecipeManager
* Commented out undefined functions `gt.gtk_enter()` and ` gt.gtk_leave()`. These functions were defined in  `GourmetThreads` and `GourmetFauxThreads` modules. They are not defined in the current `threadManager` module.
* Commented out unused functions: `reset_prog_thr` and `reset_prog_thr`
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
1. Run `autoflake` to automatically remove unused imports and split single line multiple imports in to multiple line imports. This improves the conversion success of `pygi-convert.sh`
1. Run `isort` to clean up imports
1. Check/Verify the changes made (e.g. using `git diff`)
1. Run Gourmet and perform a sanity test
1. Commit changes

## Step 2: Run pygi-convert Script
Before PyGObject 3, bindings where not generated automatically through gobject introspection and where provided
as separate Python libraries like pygobject, pygtk, pygst etc. They are called static bindings.
1. Run the PyGi convert script to covert naming differences between pygtk static and pygobject dynamic bindings. Execute `./pygi-convert.sh *` from gourmet root directory.
1. Check/Verify the changes made (e.g. using `git diff`)
1. Remove or replace any remaining static bindings, i.e. `import gtk`, `import gdk`, `import glib`, `import gobject` (`git grep -w gtk`)
1. Clean up imports (isort)
1. Check/Verify the changes made (e.g. using `git diff`)
1. Try to run Gourmet
1. Review and fix errors
1. Rinse and repeat
1. Continue porting by hand

## Step 3: Update GTK Library Constants, APIs and Default Settings
There are a bunch of changes in the structure of the library. Most constants like `gtk.CONSTANT_NAME` have changed to something like `Gtk.SubLibrary.NAME`.

But last thing is that the library has a bunch of changes in the API. Classes, methods, properties, arguments and return values have all changed. So expect the unexpected!

manually set the "Show text" parameter of 'Gtk.ProgressBar' to "Yes" in Glade to get text to display on top of 'Gtk.ProgressBar'. Default setting changed?

If `Gtk.ListStore` is manually set to take an `int`, it will only take an `int`. 

Gtk.TreeViewColumn.set_cell_data_func

# Step 5: Migrate 
1. expose-event
2. widgets that have been killed and replaced.


# Step 6: Replace Deprecated Modules
1. 'gtk.Tooltips' --> 'Gtk.Tooltip'
1. 'gtk.ComboBox.get_active_text' --> 'Gtk.ComboBoxText.get_active_text'


# Step 7: Update window themes
1. The themes changed completely between GTK+ 2 and GTK+ 3. GTK+ 3 uses CSS engine

# Clean-Up Log
```
saxon@smithwicks:~/projects/gourmet-dev$ pychecker gourmet/GourmetRecipeManager.py 
Processing module GourmetRecipeManager (gourmet/GourmetRecipeManager.py)...
usage: gourmet [-h] [--version] [--database-url DB_URL]
               [--plugin-directory HTML_PLUGIN_DIR] [--use-threads]
               [--disable-threads] [--gourmet-directory GOURMETDIR]
               [--debug-threading-interval THREAD_DEBUG_INTERVAL]
               [--debug-threading] [--debug-file DEBUG_FILE] [--showtimes]
               [--disable-psyco] [-q | -v]
gourmet: error: unrecognized arguments: gourmet/GourmetRecipeManager.py
Maybe using django?
Then you can ignore this :)
/usr/lib/python2.7/dist-packages/gi/types.py:282: RuntimeWarning: Mixin class gourmet.plugin.UIModule is an old style class, please update this to derive from "object".
  RuntimeWarning)
/usr/lib/python2.7/dist-packages/gi/types.py:282: RuntimeWarning: Mixin class plugin.UIModule is an old style class, please update this to derive from "object".
  RuntimeWarning)
  Caught exception importing module GourmetRecipeManager:
    File "/usr/lib/python2.7/dist-packages/pychecker/pcmodules.py", line 540, in setupMainCode()
      module = imp.load_module(self.moduleName, handle, filename, smt)
    File "gourmet/GourmetRecipeManager.py", line 16, in <module>()
      import prefs, prefsGui, shopgui, reccard
    File "gourmet/shopgui.py", line 3, in <module>()
      import recipeManager, convert, reccard, prefs
    File "gourmet/reccard.py", line 16, in <module>()
      from gtk_extras import WidgetSaver, timeEntry, ratingWidget, TextBufferMarkup
    File "gourmet/gtk_extras/TextBufferMarkup.py", line 22, in <module>()
      class PangoBuffer (gtk.TextBuffer):
    File "gourmet/gtk_extras/TextBufferMarkup.py", line 24, in PangoBuffer()
      'family':[pango.AttrFamily,""],
    File "/usr/lib/python2.7/dist-packages/gi/overrides/__init__.py", line 39, in __getattr__()
      return getattr(self._introspection_module, name)
    File "/usr/lib/python2.7/dist-packages/gi/module.py", line 137, in __getattr__()
      self.__name__, name))
  AttributeError: 'gi.repository.Pango' object has no attribute 'AttrFamily'

Warnings...

gourmet/GourmetRecipeManager.py:1: NOT PROCESSED UNABLE TO IMPORT
saxon@smithwicks:~/projects/gourmet-dev$ vulture gourmet/GourmetRecipeManager.py
gourmet/GourmetRecipeManager.py:17: unused import 'exporters' (90% confidence)
gourmet/GourmetRecipeManager.py:26: unused import 'launch_url' (90% confidence)
gourmet/GourmetRecipeManager.py:40: unused import 'rtf_exporter' (90% confidence)
gourmet/GourmetRecipeManager.py:41: unused variable 'rtf' (60% confidence)
gourmet/GourmetRecipeManager.py:44: unused variable 'rtf' (60% confidence)
gourmet/GourmetRecipeManager.py:74: unused attribute 'star_generator' (60% confidence)
gourmet/GourmetRecipeManager.py:101: unused variable 'p' (60% confidence)
gourmet/GourmetRecipeManager.py:104: unused variable 'prefname' (60% confidence)
gourmet/GourmetRecipeManager.py:106: unused attribute 'USE_FRACTIONS' (60% confidence)
gourmet/GourmetRecipeManager.py:108: unused attribute 'USE_FRACTIONS' (60% confidence)
gourmet/GourmetRecipeManager.py:119: unused function 'update_splash' (60% confidence)
gourmet/GourmetRecipeManager.py:128: unused function 'show_progress_dialog' (60% confidence)
gourmet/GourmetRecipeManager.py:143: unused attribute 'prog' (60% confidence)
gourmet/GourmetRecipeManager.py:184: unused attribute 'umodel' (60% confidence)
gourmet/GourmetRecipeManager.py:186: unused attribute 'inginfo' (60% confidence)
gourmet/GourmetRecipeManager.py:201: unused function 'update_reccards' (60% confidence)
gourmet/GourmetRecipeManager.py:207: unused function 'go_menu' (60% confidence)
gourmet/GourmetRecipeManager.py:233: unused attribute 'merged_go_menus' (60% confidence)
gourmet/GourmetRecipeManager.py:332: unused function 'get_attribute_model' (60% confidence)
gourmet/GourmetRecipeManager.py:431: unused attribute 'file' (60% confidence)
gourmet/GourmetRecipeManager.py:501: unused function 'do_run' (60% confidence)
gourmet/GourmetRecipeManager.py:510: unused variable 'default_searches' (60% confidence)
gourmet/GourmetRecipeManager.py:631: unused function 'set_accel_paths' (60% confidence)
gourmet/GourmetRecipeManager.py:656: unused variable 'user_data' (60% confidence)
gourmet/GourmetRecipeManager.py:672: unused variable 'mask' (60% confidence)
gourmet/GourmetRecipeManager.py:940: unused attribute 'act_on_row_widgets' (60% confidence)
gourmet/GourmetRecipeManager.py:954: unused variable 'prefname' (60% confidence)
gourmet/GourmetRecipeManager.py:969: unused attribute 'hidden' (60% confidence)
gourmet/GourmetRecipeManager.py:987: unused function 'selection_changed' (60% confidence)
gourmet/GourmetRecipeManager.py:1377: unused function 'reset_prog_thr' (60% confidence)
gourmet/GourmetRecipeManager.py:1409: unused import 'profile' (90% confidence)
saxon@smithwicks:~/projects/gourmet-dev$ pyflakes gourmet/GourmetRecipeManager.py 
gourmet/GourmetRecipeManager.py:17: 'exporters' imported but unused
gourmet/GourmetRecipeManager.py:26: 'gglobals.launch_url' imported but unused
gourmet/GourmetRecipeManager.py:40: 'exporters.rtf_exporter' imported but unused
gourmet/GourmetRecipeManager.py:473: undefined name 'use_threads'
gourmet/GourmetRecipeManager.py:703: local variable 'r' is assigned to but never used
gourmet/GourmetRecipeManager.py:1310: undefined name 'gt'
gourmet/GourmetRecipeManager.py:1313: undefined name 'gt'
gourmet/GourmetRecipeManager.py:1381: undefined name 'gt'
gourmet/GourmetRecipeManager.py:1383: undefined name 'gt'
gourmet/GourmetRecipeManager.py:1387: undefined name 'gt'
gourmet/GourmetRecipeManager.py:1390: undefined name 'gt'
gourmet/GourmetRecipeManager.py:1409: 'profile' imported but unused
saxon@smithwicks:~/projects/gourmet-dev$ pychecker gourmet/reccard.py
Processing module reccard (gourmet/reccard.py)...
usage: gourmet [-h] [--version] [--database-url DB_URL]
               [--plugin-directory HTML_PLUGIN_DIR] [--use-threads]
               [--disable-threads] [--gourmet-directory GOURMETDIR]
               [--debug-threading-interval THREAD_DEBUG_INTERVAL]
               [--debug-threading] [--debug-file DEBUG_FILE] [--showtimes]
               [--disable-psyco] [-q | -v]
gourmet: error: unrecognized arguments: gourmet/reccard.py
Maybe using django?
Then you can ignore this :)

Warnings...

gourmet/gglobals.py:142: No module attribute (startfile) found

gourmet/reccard.py:245: Statement appears to have no effect
gourmet/reccard.py:656: No global (gt) found
gourmet/reccard.py:1428: Methods (get_text) in Undo.UndoableEntry need to be overridden in a subclass
gourmet/reccard.py:1447: Methods (get_text) in Undo.UndoableEntry need to be overridden in a subclass
gourmet/reccard.py:2539: Invalid arguments to (__init__), got 1, expected between 3 and 11
gourmet/reccard.py:2552: Invalid arguments to (__init__), got 1, expected between 3 and 11

gourmet/recindex.py:523: (iter) shadows builtin
gourmet/recindex.py:574: Passing a constant string to getattr, consider direct reference
gourmet/recindex.py:628: No class attribute (visible) found

171 errors suppressed, use -#/--limit to increase the number of errors displayed
saxon@smithwicks:~/projects/gourmet-dev$ vulture gourmet/reccard.py
gourmet/reccard.py:16: unused import 'ratingWidget' (90% confidence)
gourmet/reccard.py:16: unused import 'timeEntry' (90% confidence)
gourmet/reccard.py:54: unused attribute 'amount' (60% confidence)
gourmet/reccard.py:409: unused import 'shopgui' (90% confidence)
gourmet/reccard.py:419: unused function 'add_plugin_to_left_notebook' (60% confidence)
gourmet/reccard.py:430: unused function 'remove_plugin_from_left_notebook' (60% confidence)
gourmet/reccard.py:654: unused variable 'url' (60% confidence)
gourmet/reccard.py:665: unused variable 'lbl' (60% confidence)
gourmet/reccard.py:670: unused variable 'ib' (60% confidence)
gourmet/reccard.py:670: unused variable 'response_id' (60% confidence)
gourmet/reccard.py:761: unused function 'create_ing_alist' (60% confidence)
gourmet/reccard.py:850: unused attribute 'page_specific_handlers' (60% confidence)
gourmet/reccard.py:853: unused attribute 'widgets_changed_since_save' (60% confidence)
gourmet/reccard.py:921: unused function 'add_plugin' (60% confidence)
gourmet/reccard.py:1019: unused attribute '__edited' (60% confidence)
gourmet/reccard.py:1044: unused attribute 'widgets_changed_since_save' (60% confidence)
gourmet/reccard.py:1389: unused attribute 'db_prop' (60% confidence)
gourmet/reccard.py:1402: unused attribute 'db_prop' (60% confidence)
gourmet/reccard.py:1625: unused attribute 'images' (60% confidence)
gourmet/reccard.py:1654: unused attribute 'db_prop' (60% confidence)
gourmet/reccard.py:1699: unused variable 'ING_COL' (60% confidence)
gourmet/reccard.py:1700: unused variable 'AMT_COL' (60% confidence)
gourmet/reccard.py:1701: unused variable 'UNIT_COL' (60% confidence)
gourmet/reccard.py:1702: unused variable 'ITEM_COL' (60% confidence)
gourmet/reccard.py:1703: unused variable 'OPTIONAL_COL' (60% confidence)
gourmet/reccard.py:1760: unused variable 'undoable' (60% confidence)
gourmet/reccard.py:1804: unused variable 'shop_cat' (60% confidence)
gourmet/reccard.py:1806: unused variable 'undoable' (60% confidence)
gourmet/reccard.py:1819: unused variable 'shop_cat' (60% confidence)
gourmet/reccard.py:2278: unused function 'my_isearch' (60% confidence)
gourmet/reccard.py:2339: unused variable 'cellrenderer' (60% confidence)
gourmet/reccard.py:2396: unused variable 'msg' (60% confidence)
gourmet/reccard.py:2505: unused variable 'info' (60% confidence)
gourmet/reccard.py:2505: unused variable 'timestamp' (60% confidence)
gourmet/reccard.py:2622: unused variable 'density' (60% confidence)
gourmet/reccard.py:2847: unused function 'inverse' (60% confidence)
gourmet/reccard.py:2864: unused class 'IngInfo' (60% confidence)
gourmet/reccard.py:2880: unused attribute 'manually' (60% confidence)
gourmet/reccard.py:2910: unused function 'change_key' (60% confidence)
gourmet/reccard.py:2931: unused function 'disconnect_manually' (60% confidence)
gourmet/reccard.py:2932: unused attribute 'manually' (60% confidence)
gourmet/reccard.py:2935: unused function 'reconnect_manually' (60% confidence)
gourmet/reccard.py:2936: unused attribute 'manually' (60% confidence)
gourmet/reccard.py:3007: unused function 'rec_tree_select_rec' (60% confidence)
gourmet/reccard.py:3086: unused attribute '_in_update_from_yield' (60% confidence)
gourmet/reccard.py:3090: unused attribute 'ret' (60% confidence)
gourmet/reccard.py:3091: unused attribute '_in_update_from_yield' (60% confidence)
gourmet/reccard.py:3099: unused attribute 'ret' (60% confidence)
gourmet/reccard.py:3118: unused import 'pdb' (90% confidence)
gourmet/reccard.py:3128: unsatisfiable 'if' condition (100% confidence)
saxon@smithwicks:~/projects/gourmet-dev$ pyflakes gourmet/reccard.py
gourmet/reccard.py:16: 'gtk_extras.ratingWidget' imported but unused
gourmet/reccard.py:16: 'gtk_extras.timeEntry' imported but unused
gourmet/reccard.py:409: 'shopgui' imported but unused
gourmet/reccard.py:573: local variable 'opt' is assigned to but never used
gourmet/reccard.py:656: undefined name 'gt'
gourmet/reccard.py:674: undefined name 'gt'
gourmet/reccard.py:1317: local variable 'text' is assigned to but never used
gourmet/reccard.py:2309: local variable 'd' is assigned to but never used
gourmet/reccard.py:2622: local variable 'density' is assigned to but never used
gourmet/reccard.py:2735: local variable 'gi' is assigned to but never used
gourmet/reccard.py:3030: local variable 'iter' is assigned to but never used
gourmet/reccard.py:3118: 'pdb' imported but unused
saxon@smithwicks:~/projects/gourmet-dev$ pychecker gourmet/gglobals.py
Processing module gglobals (gourmet/gglobals.py)...
usage: gourmet [-h] [--version] [--database-url DB_URL]
               [--plugin-directory HTML_PLUGIN_DIR] [--use-threads]
               [--disable-threads] [--gourmet-directory GOURMETDIR]
               [--debug-threading-interval THREAD_DEBUG_INTERVAL]
               [--debug-threading] [--debug-file DEBUG_FILE] [--showtimes]
               [--disable-psyco] [-q | -v]
gourmet: error: unrecognized arguments: gourmet/gglobals.py
Maybe using django?
Then you can ignore this :)

Warnings...

gourmet/gglobals.py:130: Local variable (attr) shadows global defined on line 135
gourmet/gglobals.py:142: No module attribute (startfile) found
gourmet/gglobals.py:148: Local variable (label) shadows global defined on line 177
gourmet/gglobals.py:152: Local variable (label) shadows global defined on line 177
gourmet/gglobals.py:154: Local variable (label) shadows global defined on line 177
gourmet/gglobals.py:166: Local variable (stock_id) shadows global defined on line 177
gourmet/gglobals.py:168: Local variable (stock_id) shadows global defined on line 177
gourmet/gglobals.py:169: Local variable (label) shadows global defined on line 177
gourmet/gglobals.py:170: Local variable (modifier) shadows global defined on line 177
gourmet/gglobals.py:171: Local variable (keyval) shadows global defined on line 177

4 errors suppressed, use -#/--limit to increase the number of errors displayed
saxon@smithwicks:~/projects/gourmet-dev$ vulture gourmet/gglobals.py
gourmet/gglobals.py:7: unused variable 'tmpdir' (60% confidence)
gourmet/gglobals.py:36: unreachable code after 'raise' (100% confidence)
gourmet/gglobals.py:47: unused variable 'use_threads' (60% confidence)
gourmet/gglobals.py:53: unused variable 'uibase' (60% confidence)
gourmet/gglobals.py:68: unused variable 'style_dir' (60% confidence)
gourmet/gglobals.py:70: unused variable 'icondir' (60% confidence)
gourmet/gglobals.py:100: unused variable 'INT_REC_ATTRS' (60% confidence)
gourmet/gglobals.py:101: unused variable 'FLOAT_REC_ATTRS' (60% confidence)
gourmet/gglobals.py:102: unused variable 'TEXT_ATTR_DIC' (60% confidence)
gourmet/gglobals.py:112: unused variable 'DEFAULT_ATTR_ORDER' (60% confidence)
gourmet/gglobals.py:124: unused variable 'DEFAULT_TEXT_ATTR_ORDER' (60% confidence)
gourmet/gglobals.py:128: unused variable 'widget' (60% confidence)
gourmet/gglobals.py:134: unused variable 'DEFAULT_HIDDEN_COLUMNS' (60% confidence)
gourmet/gglobals.py:140: unused function 'launch_url' (60% confidence)
gourmet/gglobals.py:140: unused variable 'ext' (60% confidence)
saxon@smithwicks:~/projects/gourmet-dev$ pyflakes gourmet/gglobals.py
```