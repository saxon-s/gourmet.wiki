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
# Pychecker Log (gourmet/*.py)
```
saxon@smithwicks:~/projects/gourmet-dev$ pychecker -# 1000 gourmet/*.py
Processing module batchEditor (gourmet/batchEditor.py)...
usage: gourmet [-h] [--version] [--database-url DB_URL]
               [--plugin-directory HTML_PLUGIN_DIR] [--use-threads]
               [--disable-threads] [--gourmet-directory GOURMETDIR]
               [--debug-threading-interval THREAD_DEBUG_INTERVAL]
               [--debug-threading] [--debug-file DEBUG_FILE] [--showtimes]
               [--disable-psyco] [-q | -v]
gourmet: error: unrecognized arguments: -# 1000 gourmet/batchEditor.py gourmet/check_encodings.py gourmet/clockDB.py gourmet/convert.py gourmet/gdebug.py gourmet/gglobals.py gourmet/GourmetRecipeManager.py gourmet/ImageExtras.py gourmet/__init__.py gourmet/keymanager.py gourmet/OptionParser.py gourmet/plugin_gui.py gourmet/plugin_loader.py gourmet/plugin.py gourmet/prefsGui.py gourmet/prefs.py gourmet/profileImport.py gourmet/reccard.py gourmet/recindex.py gourmet/recipeIdentifier.py gourmet/recipeManager.py gourmet/settings.py gourmet/shopEditor.py gourmet/shopgui.py gourmet/shopping.py gourmet/sound_gst.py gourmet/sound.py gourmet/sound_pyglet.py gourmet/sound_windows.py gourmet/test_convert.py gourmet/test_plugin_loader.py gourmet/threadManager.py gourmet/timer.py gourmet/timeScanner.py gourmet/Undo.py gourmet/version.py
Maybe using django?
Then you can ignore this :)
Processing module check_encodings (gourmet/check_encodings.py)...
Processing module clockDB (gourmet/clockDB.py)...
Processing module convert (gourmet/convert.py)...
Processing module gdebug (gourmet/gdebug.py)...
Processing module gglobals (gourmet/gglobals.py)...
Processing module GourmetRecipeManager (gourmet/GourmetRecipeManager.py)...
Processing module ImageExtras (gourmet/ImageExtras.py)...
Processing module __init__ (gourmet/__init__.py)...
Processing module keymanager (gourmet/keymanager.py)...
Processing module OptionParser (gourmet/OptionParser.py)...
Processing module plugin_gui (gourmet/plugin_gui.py)...
Processing module plugin_loader (gourmet/plugin_loader.py)...
Processing module plugin (gourmet/plugin.py)...
Processing module prefsGui (gourmet/prefsGui.py)...
Processing module prefs (gourmet/prefs.py)...
Processing module profileImport (gourmet/profileImport.py)...
  ImportError: No module named testImporters
Processing module reccard (gourmet/reccard.py)...
Processing module recindex (gourmet/recindex.py)...
Processing module recipeIdentifier (gourmet/recipeIdentifier.py)...
Processing module recipeManager (gourmet/recipeManager.py)...
Processing module settings (gourmet/settings.py)...
Processing module shopEditor (gourmet/shopEditor.py)...
  Caught exception importing module shopEditor:
    File "/usr/lib/python2.7/dist-packages/pychecker/pcmodules.py", line 540, in setupMainCode()
      module = imp.load_module(self.moduleName, handle, filename, smt)
    File "gourmet/shopEditor.py", line 7, in <module>()
      class ShopEditor:
    File "gourmet/shopEditor.py", line 14, in ShopEditor()
      def __init__ (self, rd=backends.db.recipeManager(), rg=None):
  AttributeError: 'module' object has no attribute 'recipeManager'
Processing module shopgui (gourmet/shopgui.py)...
Processing module shopping (gourmet/shopping.py)...
Processing module sound_gst (gourmet/sound_gst.py)...
  ImportError: No module named pygst
Processing module sound (gourmet/sound.py)...
Processing module sound_pyglet (gourmet/sound_pyglet.py)...
Processing module sound_windows (gourmet/sound_windows.py)...
  ImportError: No module named winsound
Processing module test_convert (gourmet/test_convert.py)...
Processing module test_plugin_loader (gourmet/test_plugin_loader.py)...
/usr/lib/python2.7/dist-packages/gobject/__init__.py:115: Warning: cannot register existing type 'StarImage'
  type_register(cls, namespace.get('__gtype_name__'))
  Caught exception importing module test_plugin_loader:
    File "/usr/lib/python2.7/dist-packages/pychecker/pcmodules.py", line 540, in setupMainCode()
      module = imp.load_module(self.moduleName, handle, filename, smt)
    File "gourmet/test_plugin_loader.py", line 12, in <module>()
      import gourmet.GourmetRecipeManager
    File "gourmet/GourmetRecipeManager.py", line 16, in <module>()
      import prefs, prefsGui, shopgui, reccard
    File "gourmet/shopgui.py", line 3, in <module>()
      import recipeManager, convert, reccard, prefs
    File "gourmet/reccard.py", line 13, in <module>()
      from recindex import RecIndex
    File "gourmet/recindex.py", line 6, in <module>()
      from gtk_extras import WidgetSaver, ratingWidget, cb_extras as cb, \
    File "gourmet/gtk_extras/ratingWidget.py", line 152, in <module>()
      class StarImage (gtk.Image):
    File "/usr/lib/python2.7/dist-packages/gobject/__init__.py", line 60, in __init__()
      cls._type_register(cls.__dict__)
    File "/usr/lib/python2.7/dist-packages/gobject/__init__.py", line 115, in _type_register()
      type_register(cls, namespace.get('__gtype_name__'))
  RuntimeError: could not create new GType: StarImage (subclass of GtkImage)
Processing module threadManager (gourmet/threadManager.py)...
Processing module timer (gourmet/timer.py)...
Processing module timeScanner (gourmet/timeScanner.py)...
/usr/lib/python2.7/dist-packages/gobject/__init__.py:115: Warning: cannot register existing type 'LinkedTimeView'
  type_register(cls, namespace.get('__gtype_name__'))
  Caught exception importing module timeScanner:
    File "/usr/lib/python2.7/dist-packages/pychecker/pcmodules.py", line 540, in setupMainCode()
      module = imp.load_module(self.moduleName, handle, filename, smt)
    File "gourmet/timeScanner.py", line 36, in <module>()
      class LinkedTimeView (LinkedTextView.LinkedTextView):
    File "/usr/lib/python2.7/dist-packages/gobject/__init__.py", line 60, in __init__()
      cls._type_register(cls.__dict__)
    File "/usr/lib/python2.7/dist-packages/gobject/__init__.py", line 115, in _type_register()
      type_register(cls, namespace.get('__gtype_name__'))
  RuntimeError: could not create new GType: LinkedTimeView (subclass of LinkedTextView)
Processing module Undo (gourmet/Undo.py)...
Processing module version (gourmet/version.py)...

Warnings...

[system path]/gettext.py:663: Local variable (n) shadows global defined on line 639 in file gourmet/convert.py

[system path]/threading.py:66: (format) shadows builtin
[system path]/threading.py:74: (format) shadows builtin

[system path]/unittest/case.py:608: self is not first method argument
[system path]/unittest/case.py:609: No method arguments, should have self as argument

gourmet/GourmetRecipeManager.py:2: Imported module (string) not used
gourmet/GourmetRecipeManager.py:2: Module (os) re-imported
gourmet/GourmetRecipeManager.py:17: Imported module (exporters) not used
gourmet/GourmetRecipeManager.py:40: Using import and from ... import for (exporters)
gourmet/GourmetRecipeManager.py:89: Parameter (args) not used
gourmet/GourmetRecipeManager.py:99: No class attribute (forget_remembered_optional_ingredients) found
gourmet/GourmetRecipeManager.py:104: Parameter (args) not used
gourmet/GourmetRecipeManager.py:104: Parameter (p) not used
gourmet/GourmetRecipeManager.py:104: Parameter (prefname) not used
gourmet/GourmetRecipeManager.py:135: No class attribute (app) found
gourmet/GourmetRecipeManager.py:136: No class attribute (pause_cb) found
gourmet/GourmetRecipeManager.py:137: No class attribute (stop_cb) found
gourmet/GourmetRecipeManager.py:140: Modifying parameter (progress_dialog_kwargs) with a default value may have unexpected consequences
gourmet/GourmetRecipeManager.py:152: Invalid arguments to (setattr), got 2, expected 3
gourmet/GourmetRecipeManager.py:152: Parameter (args) not used
gourmet/GourmetRecipeManager.py:214: No class attribute (app) found
gourmet/GourmetRecipeManager.py:214: Parameter (args) not used
gourmet/GourmetRecipeManager.py:321: No class attribute (rg) found
gourmet/GourmetRecipeManager.py:323: No class attribute (rg) found
gourmet/GourmetRecipeManager.py:325: No class attribute (rg) found
gourmet/GourmetRecipeManager.py:327: No class attribute (rg) found
gourmet/GourmetRecipeManager.py:347: Parameter (args) not used
gourmet/GourmetRecipeManager.py:418: Parameter (args) not used
gourmet/GourmetRecipeManager.py:429: No class attribute (exportXML) found
gourmet/GourmetRecipeManager.py:433: No class attribute (message) found
gourmet/GourmetRecipeManager.py:434: No class attribute (loader) found
gourmet/GourmetRecipeManager.py:442: No class attribute (app) found
gourmet/GourmetRecipeManager.py:473: No global (use_threads) found
gourmet/GourmetRecipeManager.py:474: No class attribute (_threads) found
gourmet/GourmetRecipeManager.py:554: Parameter (dialog) not used
gourmet/GourmetRecipeManager.py:564: Parameter (args) not used
gourmet/GourmetRecipeManager.py:583: Parameter (args) not used
gourmet/GourmetRecipeManager.py:600: Parameter (args) not used
gourmet/GourmetRecipeManager.py:604: Parameter (args) not used
gourmet/GourmetRecipeManager.py:625: (iter) shadows builtin
gourmet/GourmetRecipeManager.py:656: Parameter (dialog) not used
gourmet/GourmetRecipeManager.py:656: Parameter (user_data) not used
gourmet/GourmetRecipeManager.py:680: Object (splash) has no attribute (label)
gourmet/GourmetRecipeManager.py:681: Object (splash) has no attribute (label)
gourmet/GourmetRecipeManager.py:682: Object (splash) has no attribute (label)
gourmet/GourmetRecipeManager.py:688: Object (splash) has no attribute (label)
gourmet/GourmetRecipeManager.py:689: Object (splash) has no attribute (label)
gourmet/GourmetRecipeManager.py:701: Local variable (r) not used
gourmet/GourmetRecipeManager.py:701: Object (splash) has no attribute (label)
gourmet/GourmetRecipeManager.py:702: Catching a non-Exception object (RecGui)
gourmet/GourmetRecipeManager.py:725: Parameter (args) not used
gourmet/GourmetRecipeManager.py:727: No class attribute (get_selected_recs_from_rec_tree) found
gourmet/GourmetRecipeManager.py:730: No class attribute (rd) found
gourmet/GourmetRecipeManager.py:732: No class attribute (app) found
gourmet/GourmetRecipeManager.py:733: No class attribute (prefs) found
gourmet/GourmetRecipeManager.py:736: Parameter (args) not used
gourmet/GourmetRecipeManager.py:737: No class attribute (app) found
gourmet/GourmetRecipeManager.py:737: No class attribute (importManager) found
gourmet/GourmetRecipeManager.py:739: Parameter (args) not used
gourmet/GourmetRecipeManager.py:740: No class attribute (importManager) found
gourmet/GourmetRecipeManager.py:740: No class attribute (window) found
gourmet/GourmetRecipeManager.py:746: No class attribute (rd) found
gourmet/GourmetRecipeManager.py:748: No class attribute (get_selected_recs_from_rec_tree) found
gourmet/GourmetRecipeManager.py:751: No class attribute (prefs) found
gourmet/GourmetRecipeManager.py:752: No class attribute (set_progress_thr) found
gourmet/GourmetRecipeManager.py:753: No class attribute (app) found
gourmet/GourmetRecipeManager.py:762: Parameter (args) not used
gourmet/GourmetRecipeManager.py:764: No class attribute (get_selected_recs_from_rec_tree) found
gourmet/GourmetRecipeManager.py:774: No class attribute (app) found
gourmet/GourmetRecipeManager.py:783: No class attribute (app) found
gourmet/GourmetRecipeManager.py:787: No class attribute (prefs) found
gourmet/GourmetRecipeManager.py:787: No class attribute (rd) found
gourmet/GourmetRecipeManager.py:787: No class attribute (sl) found
gourmet/GourmetRecipeManager.py:788: No class attribute (sl) found
gourmet/GourmetRecipeManager.py:789: No class attribute (sl) found
gourmet/GourmetRecipeManager.py:791: Parameter (args) not used
gourmet/GourmetRecipeManager.py:792: No class attribute (get_selected_recs_from_rec_tree) found
gourmet/GourmetRecipeManager.py:823: No class attribute (rd) found
gourmet/GourmetRecipeManager.py:828: No class attribute (rd) found
gourmet/GourmetRecipeManager.py:830: No class attribute (rd) found
gourmet/GourmetRecipeManager.py:831: No class attribute (rmodel) found
gourmet/GourmetRecipeManager.py:835: No class attribute (update_attribute_models) found
gourmet/GourmetRecipeManager.py:946: Parameter (args) not used
gourmet/GourmetRecipeManager.py:954: Parameter (prefname) not used
gourmet/GourmetRecipeManager.py:983: Comparisons with False are not necessary and may not work as expected
gourmet/GourmetRecipeManager.py:983: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1037: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1037: Parameter (tv) not used
gourmet/GourmetRecipeManager.py:1107: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1139: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1173: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1183: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1193: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1195: Methods (rec_tree_select_rec) in RecTrash need to be overridden in a subclass
gourmet/GourmetRecipeManager.py:1200: Parameter (widget) not used
gourmet/GourmetRecipeManager.py:1206: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1206: Parameter (kwargs) not used
gourmet/GourmetRecipeManager.py:1278: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1278: Parameter (model) not used
gourmet/GourmetRecipeManager.py:1310: No global (gt) found
gourmet/GourmetRecipeManager.py:1319: Parameter (button) not used
gourmet/GourmetRecipeManager.py:1354: No class attribute (pauseid) found
gourmet/GourmetRecipeManager.py:1355: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1357: No class attribute (pauseid) found
gourmet/GourmetRecipeManager.py:1361: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1369: No class attribute (lock) found
gourmet/GourmetRecipeManager.py:1394: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1396: Overridden method (quit) doesn't match signature in class (GourmetRecipeManager.GourmetApplication)
gourmet/GourmetRecipeManager.py:1396: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1404: Catching a non-Exception object (RecGui)
gourmet/GourmetRecipeManager.py:1405: Function return types are inconsistent
gourmet/GourmetRecipeManager.py:1409: Module (os.path) re-imported

gourmet/ImageExtras.py:5: Module (Image) re-imported
gourmet/ImageExtras.py:8: tempfile.mktemp is deprecated
gourmet/ImageExtras.py:20: Local variable (resised) not used
gourmet/ImageExtras.py:56: tempfile.mktemp is deprecated
gourmet/ImageExtras.py:79: tempfile.mktemp is deprecated

gourmet/Undo.py:16: Function (__init__) has too many arguments (12)
gourmet/Undo.py:76: Base class (Undo.UndoableObject) __init__() not called
gourmet/Undo.py:82: Parameter (args) not used
gourmet/Undo.py:216: Parameter (args) not used
gourmet/Undo.py:318: Parameter (args) not used
gourmet/Undo.py:372: Parameter (args) not used
gourmet/Undo.py:388: Parameter (args) not used
gourmet/Undo.py:403: Parameter (args) not used
gourmet/Undo.py:450: Comparisons with False are not necessary and may not work as expected
gourmet/Undo.py:484: Invalid arguments to (__add__), got 1, expected 2
gourmet/Undo.py:485: Invalid arguments to (__contains__), got 1, expected 2
gourmet/Undo.py:486: Invalid arguments to (__delitem__), got 1, expected 2
gourmet/Undo.py:487: Invalid arguments to (__delslice__), got 1, expected 3
gourmet/Undo.py:489: Invalid arguments to (__eq__), got 1, expected 2
gourmet/Undo.py:490: Invalid arguments to (__ge__), got 1, expected 2
gourmet/Undo.py:491: Invalid arguments to (__getitem__), got 1, expected 2
gourmet/Undo.py:492: Invalid arguments to (__getslice__), got 1, expected 3
gourmet/Undo.py:493: Invalid arguments to (__gt__), got 1, expected 2
gourmet/Undo.py:495: Invalid arguments to (__iadd__), got 1, expected 2
gourmet/Undo.py:496: Invalid arguments to (__imul__), got 1, expected 2
gourmet/Undo.py:498: Invalid arguments to (__le__), got 1, expected 2
gourmet/Undo.py:500: Invalid arguments to (__lt__), got 1, expected 2
gourmet/Undo.py:501: Invalid arguments to (__mul__), got 1, expected 2
gourmet/Undo.py:502: Invalid arguments to (__ne__), got 1, expected 2
gourmet/Undo.py:505: Invalid arguments to (__reduce_ex__), got 1, expected 2
gourmet/Undo.py:507: Invalid arguments to (__rmul__), got 1, expected 2
gourmet/Undo.py:508: Invalid arguments to (__setitem__), got 1, expected 3
gourmet/Undo.py:509: Invalid arguments to (__setslice__), got 1, expected 4
gourmet/Undo.py:546: Parameter (hid) not used
gourmet/Undo.py:559: Module (gtk) re-imported
gourmet/Undo.py:584: Methods (get_text) in UndoableEntry need to be overridden in a subclass
gourmet/Undo.py:596: Parameter (args) not used

gourmet/__init__.py:5: Imported module (gglobals) not used
gourmet/__init__.py:6: Imported module (defaults.defaults) not used
gourmet/__init__.py:7: Imported module (convert) not used
gourmet/__init__.py:8: Imported module (keymanager) not used
gourmet/__init__.py:9: Imported module (shopping) not used
gourmet/__init__.py:10: Imported module (os) not used
gourmet/__init__.py:11: Imported module (ImageExtras) not used
gourmet/__init__.py:19: Parameter (args) not used

gourmet/backends/db.py:168: Local variable (instr) not used
gourmet/backends/db.py:199: Local variable (on_connect) not used
gourmet/backends/db.py:199: Parameter (con_record) not used
gourmet/backends/db.py:234: No class attribute (__table_to_object__) found
gourmet/backends/db.py:462: Function (update_version_info) has too many lines (215)
gourmet/backends/db.py:617: Local variable (url) not used
gourmet/backends/db.py:729: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/backends/db.py:730: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/backends/db.py:763: Parameter (sort_by) not used
gourmet/backends/db.py:775: No class attribute (nutrition_table) found
gourmet/backends/db.py:778: No class attribute (nutrition_table) found
gourmet/backends/db.py:786: No class attribute (nutrition_table) found
gourmet/backends/db.py:788: No class attribute (nutrition_table) found
gourmet/backends/db.py:790: No class attribute (nutrition_table) found
gourmet/backends/db.py:801: [].append() only takes 1 argument in Python 1.6 and above for (joins)
gourmet/backends/db.py:825: Statement appears to have no effect
gourmet/backends/db.py:865: Modifying parameter (sort_by) with a default value may have unexpected consequences
gourmet/backends/db.py:905: No global (crit) found
gourmet/backends/db.py:1050: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/backends/db.py:1051: Comparisons with False are not necessary and may not work as expected
gourmet/backends/db.py:1051: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/backends/db.py:1055: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/backends/db.py:1059: Comparisons with False are not necessary and may not work as expected
gourmet/backends/db.py:1075: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/backends/db.py:1076: Comparisons with False are not necessary and may not work as expected
gourmet/backends/db.py:1076: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/backends/db.py:1083: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/backends/db.py:1085: Comparisons with False are not necessary and may not work as expected
gourmet/backends/db.py:1194: Invalid arguments to (fetch_all), got 0, expected between 1 and 2
gourmet/backends/db.py:1196: Invalid arguments to (fetch_all), got 0, expected between 1 and 2
gourmet/backends/db.py:1198: Invalid arguments to (fetch_all), got 0, expected between 1 and 2
gourmet/backends/db.py:1234: Parameter (accept_ids) not used
gourmet/backends/db.py:1302: Local variable (rp) not used
gourmet/backends/db.py:1411: Local variable (qr) not used
gourmet/backends/db.py:1428: (id) shadows builtin
gourmet/backends/db.py:1430: (id) shadows builtin
gourmet/backends/db.py:1465: Local variable (sqlalchemy) not used
gourmet/backends/db.py:1567: (id) shadows builtin
gourmet/backends/db.py:1587: Passing a constant string to getattr, consider direct reference
gourmet/backends/db.py:1589: Passing a constant string to getattr, consider direct reference
gourmet/backends/db.py:1729: Invalid arguments to (__init__), got 1, expected between 2 and 3
gourmet/backends/db.py:1764: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/backends/db.py:1766: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/backends/db.py:1838: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py

gourmet/batchEditor.py:78: Parameter (dialog) not used

gourmet/check_encodings.py:31: (file) shadows builtin
gourmet/check_encodings.py:119: Parameter (args) not used
gourmet/check_encodings.py:163: Local variable (offset) not used

gourmet/clockDB.py:16: self is not first method argument
gourmet/clockDB.py:27: tempfile.mktemp is deprecated
gourmet/clockDB.py:98: Local variable (source) not used

gourmet/convert.py:19: Local variable (k) shadows global defined on line 712
gourmet/convert.py:22: Local variable (k) shadows global defined on line 712
gourmet/convert.py:23: Local variable (k) shadows global defined on line 712
gourmet/convert.py:27: Local variable (k) shadows global defined on line 712
gourmet/convert.py:28: Local variable (k) shadows global defined on line 712
gourmet/convert.py:31: Local variable (k) shadows global defined on line 712
gourmet/convert.py:32: Local variable (k) shadows global defined on line 712
gourmet/convert.py:36: Local variable (k) shadows global defined on line 712
gourmet/convert.py:93: Local variable (u) shadows global defined on line 780
gourmet/convert.py:94: Local variable (u) shadows global defined on line 780
gourmet/convert.py:110: Local variable (u) shadows global defined on line 780
gourmet/convert.py:118: Local variable (u) shadows global defined on line 780
gourmet/convert.py:124: Local variable (v) shadows global defined on line 712
gourmet/convert.py:125: Local variable (v) shadows global defined on line 712
gourmet/convert.py:145: Local variable (u) shadows global defined on line 780
gourmet/convert.py:147: Local variable (u) shadows global defined on line 780
gourmet/convert.py:148: Local variable (d) shadows global defined on line 711
gourmet/convert.py:148: Local variable (u) shadows global defined on line 780
gourmet/convert.py:149: Local variable (d) shadows global defined on line 711
gourmet/convert.py:156: Local variable (u) shadows global defined on line 780
gourmet/convert.py:160: Local variable (k) shadows global defined on line 712
gourmet/convert.py:160: Local variable (v) shadows global defined on line 712
gourmet/convert.py:161: Local variable (k) shadows global defined on line 712
gourmet/convert.py:161: Local variable (u) shadows global defined on line 780
gourmet/convert.py:163: Local variable (v) shadows global defined on line 712
gourmet/convert.py:168: Local variable (k) shadows global defined on line 712
gourmet/convert.py:168: Local variable (u) shadows global defined on line 780
gourmet/convert.py:169: Local variable (k) shadows global defined on line 712
gourmet/convert.py:169: Local variable (u) shadows global defined on line 780
gourmet/convert.py:170: Local variable (k) shadows global defined on line 712
gourmet/convert.py:170: Local variable (u) shadows global defined on line 780
gourmet/convert.py:171: Local variable (k) shadows global defined on line 712
gourmet/convert.py:174: Parameter (item) not used
gourmet/convert.py:178: (dict) shadows builtin
gourmet/convert.py:184: Function return types are inconsistent
gourmet/convert.py:208: Local variable (v) shadows global defined on line 712
gourmet/convert.py:209: Local variable (v) shadows global defined on line 712
gourmet/convert.py:210: Local variable (v) shadows global defined on line 712
gourmet/convert.py:221: Local variable (k) shadows global defined on line 712
gourmet/convert.py:222: Local variable (v) shadows global defined on line 712
gourmet/convert.py:223: Local variable (v) shadows global defined on line 712
gourmet/convert.py:224: Local variable (v) shadows global defined on line 712
gourmet/convert.py:228: Local variable (k) shadows global defined on line 712
gourmet/convert.py:259: Local variable (u) shadows global defined on line 780
gourmet/convert.py:262: (dict) shadows builtin
gourmet/convert.py:262: Local variable (u) shadows global defined on line 780
gourmet/convert.py:271: Local variable (d) shadows global defined on line 711
gourmet/convert.py:271: Local variable (u) shadows global defined on line 780
gourmet/convert.py:272: Local variable (d) shadows global defined on line 711
gourmet/convert.py:281: (dict) shadows builtin
gourmet/convert.py:287: Local variable (u) shadows global defined on line 780
gourmet/convert.py:289: Local variable (u) shadows global defined on line 780
gourmet/convert.py:330: Local variable (u) shadows global defined on line 780
gourmet/convert.py:333: Local variable (u) shadows global defined on line 780
gourmet/convert.py:335: Local variable (n) shadows global defined on line 639
gourmet/convert.py:335: Local variable (u) shadows global defined on line 780
gourmet/convert.py:342: Local variable (n) shadows global defined on line 639
gourmet/convert.py:342: Local variable (u) shadows global defined on line 780
gourmet/convert.py:344: Local variable (u) shadows global defined on line 780
gourmet/convert.py:385: Parameter (item) not used
gourmet/convert.py:399: Local variable (u) shadows global defined on line 780
gourmet/convert.py:400: Local variable (n) shadows global defined on line 639
gourmet/convert.py:400: Local variable (u) shadows global defined on line 780
gourmet/convert.py:408: Local variable (u) shadows global defined on line 780
gourmet/convert.py:412: Local variable (u) shadows global defined on line 780
gourmet/convert.py:423: Local variable (u) shadows global defined on line 780
gourmet/convert.py:432: Local variable (n) shadows global defined on line 639
gourmet/convert.py:436: Local variable (n) shadows global defined on line 639
gourmet/convert.py:535: Local variable (words) shadows global defined on line 639
gourmet/convert.py:538: Local variable (n) shadows global defined on line 639
gourmet/convert.py:538: Local variable (w) shadows global defined on line 640
gourmet/convert.py:538: Local variable (words) shadows global defined on line 639
gourmet/convert.py:539: Local variable (w) shadows global defined on line 640
gourmet/convert.py:540: Local variable (w) shadows global defined on line 640
gourmet/convert.py:541: Local variable (w) shadows global defined on line 640
gourmet/convert.py:543: Local variable (n) shadows global defined on line 639
gourmet/convert.py:544: Local variable (n) shadows global defined on line 639
gourmet/convert.py:551: Catching a non-Exception object (Converter)
gourmet/convert.py:552: Function return types are inconsistent
gourmet/convert.py:648: Local variable (n) shadows global defined on line 639
gourmet/convert.py:827: Local variable (d) shadows global defined on line 711
gourmet/convert.py:828: Local variable (d) shadows global defined on line 711
gourmet/convert.py:833: Parameter (approx) not used
gourmet/convert.py:865: Local variable (n) shadows global defined on line 639
gourmet/convert.py:867: Local variable (n) shadows global defined on line 639
gourmet/convert.py:868: Local variable (n) shadows global defined on line 639
gourmet/convert.py:869: Local variable (n) shadows global defined on line 639
gourmet/convert.py:871: Local variable (n) shadows global defined on line 639
gourmet/convert.py:874: Local variable (n) shadows global defined on line 639
gourmet/convert.py:877: Local variable (n) shadows global defined on line 639
gourmet/convert.py:881: Local variable (flag) not used
gourmet/convert.py:882: Local variable (d) shadows global defined on line 711
gourmet/convert.py:890: Local variable (n) shadows global defined on line 639
gourmet/convert.py:896: Local variable (format_string) not used
gourmet/convert.py:899: Local variable (n) shadows global defined on line 639
gourmet/convert.py:900: Local variable (n) shadows global defined on line 639
gourmet/convert.py:901: Local variable (n) shadows global defined on line 639
gourmet/convert.py:902: Local variable (n) shadows global defined on line 639
gourmet/convert.py:904: Local variable (n) shadows global defined on line 639
gourmet/convert.py:907: Local variable (n) shadows global defined on line 639
gourmet/convert.py:909: Local variable (n) shadows global defined on line 639
gourmet/convert.py:912: Local variable (n) shadows global defined on line 639
gourmet/convert.py:974: Local variable (d) shadows global defined on line 711
gourmet/convert.py:974: Local variable (n) shadows global defined on line 639
gourmet/convert.py:975: Local variable (n) shadows global defined on line 639
gourmet/convert.py:976: Local variable (d) shadows global defined on line 711
gourmet/convert.py:977: Local variable (d) shadows global defined on line 711
gourmet/convert.py:977: Local variable (n) shadows global defined on line 639
gourmet/convert.py:982: Statement appears to have no effect
gourmet/convert.py:988: Statement appears to have no effect

gourmet/gdebug.py:17: Local variable (args) shadows global defined on line 1
gourmet/gdebug.py:18: Local variable (args) shadows global defined on line 1
gourmet/gdebug.py:59: Local variable (line) not used

gourmet/gglobals.py:42: Module (sys) re-imported
gourmet/gglobals.py:128: Local variable (attr) shadows global defined on line 135
gourmet/gglobals.py:129: Local variable (attr) shadows global defined on line 135
gourmet/gglobals.py:130: Local variable (attr) shadows global defined on line 135
gourmet/gglobals.py:140: Parameter (ext) not used
gourmet/gglobals.py:142: No module attribute (startfile) found
gourmet/gglobals.py:148: Local variable (label) shadows global defined on line 177
gourmet/gglobals.py:152: Local variable (label) shadows global defined on line 177
gourmet/gglobals.py:154: Local variable (label) shadows global defined on line 177
gourmet/gglobals.py:166: Local variable (stock_id) shadows global defined on line 177
gourmet/gglobals.py:168: Local variable (stock_id) shadows global defined on line 177
gourmet/gglobals.py:169: Local variable (label) shadows global defined on line 177
gourmet/gglobals.py:170: Local variable (modifier) shadows global defined on line 177
gourmet/gglobals.py:171: Local variable (keyval) shadows global defined on line 177

gourmet/gtk_extras/WidgetSaver.py:112: No class attribute (prefs) found
gourmet/gtk_extras/WidgetSaver.py:119: No class attribute (prefs) found
gourmet/gtk_extras/WidgetSaver.py:137: Parameter (args) not used

gourmet/gtk_extras/dialog_extras.py:91: Parameter (dialog) not used
gourmet/gtk_extras/dialog_extras.py:91: Parameter (params) not used
gourmet/gtk_extras/dialog_extras.py:133: Parameter (args) not used
gourmet/gtk_extras/dialog_extras.py:137: Parameter (args) not used

gourmet/gtk_extras/pageable_store.py:146: Local variable (n) not used
gourmet/gtk_extras/pageable_store.py:326: Overridden method (_setup_parent_) doesn't match signature in class (<class 'gtk_extras.pageable_store.PageableListStore'>)
gourmet/gtk_extras/pageable_store.py:360: Parameter (length) not used

gourmet/keymanager.py:1: Imported module (sys) not used
gourmet/keymanager.py:30: Module (recipeManager) re-imported
gourmet/keymanager.py:54: Local variable (ret) not used
gourmet/keymanager.py:238: No class attribute (remove_final_s) found
gourmet/keymanager.py:239: No class attribute (remove_final_s) found
gourmet/keymanager.py:290: Local variable (kvw) not used
gourmet/keymanager.py:327: Catching a non-Exception object (KeyManager)
gourmet/keymanager.py:328: Function return types are inconsistent
gourmet/keymanager.py:339: tempfile.mktemp is deprecated

gourmet/plugin.py:204: Redefining attribute (do_write) original line (190)
gourmet/plugin.py:434: Base class (plugin.UIModule) __init__() not called
gourmet/plugin.py:484: Parameter (typ) not used
gourmet/plugin.py:488: Passing a constant string to getattr, consider direct reference
gourmet/plugin.py:603: Parameter (pluggable) not used

gourmet/plugin_gui.py:73: Parameter (col) not used
gourmet/plugin_gui.py:90: Parameter (renderer) not used
gourmet/plugin_gui.py:149: Parameter (window) not used

gourmet/plugin_loader.py:4: Imported module (gobject) not used
gourmet/plugin_loader.py:222: Catching a non-Exception object (MasterLoader)
gourmet/plugin_loader.py:223: Function return types are inconsistent
gourmet/plugin_loader.py:304: No class attribute (dependencies) found
gourmet/plugin_loader.py:305: No class attribute (dependencies) found
gourmet/plugin_loader.py:338: No class attribute (klass) found
gourmet/plugin_loader.py:345: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/plugin_loader.py:346: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/plugin_loader.py:351: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/plugin_loader.py:352: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/plugin_loader.py:356: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/plugin_loader.py:366: Parameter (hook) not used
gourmet/plugin_loader.py:394: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/plugin_loader.py:395: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py
gourmet/plugin_loader.py:396: Local variable (args) shadows global defined on line 3 in file gourmet/recipeManager.py

gourmet/prefs.py:86: Catching a non-Exception object (Prefs)
gourmet/prefs.py:87: Function return types are inconsistent

gourmet/prefsGui.py:86: Parameter (args) not used
gourmet/prefsGui.py:136: Parameter (args) not used
gourmet/prefsGui.py:174: Parameter (args) not used

gourmet/profileImport.py:1: NOT PROCESSED UNABLE TO IMPORT

gourmet/reccard.py:8: Module (Image) re-imported
gourmet/reccard.py:62: Using import and from ... import for (GourmetRecipeManager)
gourmet/reccard.py:110: Parameter (args) not used
gourmet/reccard.py:224: Parameter (args) not used
gourmet/reccard.py:245: Statement appears to have no effect
gourmet/reccard.py:256: Parameter (args) not used
gourmet/reccard.py:398: Parameter (args) not used
gourmet/reccard.py:407: Parameter (args) not used
gourmet/reccard.py:409: Local variable (shopgui) not used
gourmet/reccard.py:526: No class attribute (yield_unitDisplay) found
gourmet/reccard.py:536: No class attribute (yieldsDisplay) found
gourmet/reccard.py:537: No class attribute (yieldsDisplayLabel) found
gourmet/reccard.py:548: No class attribute (yieldsDisplay) found
gourmet/reccard.py:549: No class attribute (yieldsDisplayLabel) found
gourmet/reccard.py:558: No class attribute (titleDisplay) found
gourmet/reccard.py:563: No class attribute (linkDisplay) found
gourmet/reccard.py:570: No class attribute (linkDisplayLabel) found
gourmet/reccard.py:572: Parameter (args) not used
gourmet/reccard.py:573: Local variable (opt) not used
gourmet/reccard.py:590: Parameter (args) not used
gourmet/reccard.py:593: Parameter (args) not used
gourmet/reccard.py:610: Parameter (args) not used
gourmet/reccard.py:614: No class attribute (saveEditsCB) found
gourmet/reccard.py:622: Parameter (args) not used
gourmet/reccard.py:632: Parameter (val) not used
gourmet/reccard.py:635: No class attribute (yield_unitDisplay) found
gourmet/reccard.py:639: No class attribute (yield_unitDisplay) found
gourmet/reccard.py:641: No class attribute (yield_unitDisplay) found
gourmet/reccard.py:656: No global (gt) found
gourmet/reccard.py:658: No class attribute (hide_progress_dialog) found
gourmet/reccard.py:670: Parameter (ib) not used
gourmet/reccard.py:670: Parameter (lbl) not used
gourmet/reccard.py:670: Parameter (response_id) not used
gourmet/reccard.py:670: Parameter (url) not used
gourmet/reccard.py:744: No class attribute (nutritionLabel) found
gourmet/reccard.py:763: No class attribute (get_current_rec) found
gourmet/reccard.py:769: Parameter (widg) not used
gourmet/reccard.py:780: No class attribute (display_window) found
gourmet/reccard.py:831: Base class (gtk_extras.WidgetSaver.WidgetPrefs) __init__() not called
gourmet/reccard.py:942: Parameter (module) not used
gourmet/reccard.py:989: Parameter (args) not used
gourmet/reccard.py:1021: Parameter (args) not used
gourmet/reccard.py:1043: Parameter (args) not used
gourmet/reccard.py:1061: Parameter (args) not used
gourmet/reccard.py:1065: Parameter (args) not used
gourmet/reccard.py:1068: Parameter (args) not used
gourmet/reccard.py:1088: Parameter (args) not used
gourmet/reccard.py:1092: Parameter (args) not used
gourmet/reccard.py:1150: Parameter (args) not used
gourmet/reccard.py:1173: Parameter (args) not used
gourmet/reccard.py:1231: Parameter (args) not used
gourmet/reccard.py:1240: Parameter (args) not used
gourmet/reccard.py:1240: Parameter (cb) not used
gourmet/reccard.py:1240: Parameter (data) not used
gourmet/reccard.py:1243: Parameter (args) not used
gourmet/reccard.py:1272: No class attribute (action_groups) found
gourmet/reccard.py:1300: Parameter (args) not used
gourmet/reccard.py:1308: Parameter (args) not used
gourmet/reccard.py:1316: Parameter (args) not used
gourmet/reccard.py:1317: Local variable (text) not used
gourmet/reccard.py:1428: Methods (get_text) in Undo.UndoableEntry need to be overridden in a subclass
gourmet/reccard.py:1447: Methods (get_text) in Undo.UndoableEntry need to be overridden in a subclass
gourmet/reccard.py:1567: Parameter (args) not used
gourmet/reccard.py:1582: Parameter (args) not used
gourmet/reccard.py:1643: No class attribute (action_groups) found
gourmet/reccard.py:1655: No class attribute (label) found
gourmet/reccard.py:1659: No class attribute (label) found
gourmet/reccard.py:1661: No class attribute (history) found
gourmet/reccard.py:1666: No class attribute (re) found
gourmet/reccard.py:1675: No class attribute (emit) found
gourmet/reccard.py:1742: (iter) shadows builtin
gourmet/reccard.py:1750: (iter) shadows builtin
gourmet/reccard.py:1752: (iter) shadows builtin
gourmet/reccard.py:1754: (iter) shadows builtin
gourmet/reccard.py:1755: (iter) shadows builtin
gourmet/reccard.py:1759: Parameter (undoable) not used
gourmet/reccard.py:1766: (iter) shadows builtin
gourmet/reccard.py:1793: Parameter (args) not used
gourmet/reccard.py:1798: Parameter (ingkey) not used
gourmet/reccard.py:1798: Parameter (refid) not used
gourmet/reccard.py:1798: Parameter (shop_cat) not used
gourmet/reccard.py:1798: Parameter (undoable) not used
gourmet/reccard.py:1818: Parameter (shop_cat) not used
gourmet/reccard.py:1838: (iter) shadows builtin
gourmet/reccard.py:1871: Modifying parameter (children_iters) with a default value may have unexpected consequences
gourmet/reccard.py:1921: Parameter (args) not used
gourmet/reccard.py:1975: (iter) shadows builtin
gourmet/reccard.py:2061: (next) shadows builtin
gourmet/reccard.py:2073: (iter) shadows builtin
gourmet/reccard.py:2149: (iter) shadows builtin
gourmet/reccard.py:2272: No class attribute (ss) found
gourmet/reccard.py:2272: Parameter (args) not used
gourmet/reccard.py:2278: Parameter (col) not used
gourmet/reccard.py:2278: Parameter (data) not used
gourmet/reccard.py:2295: Parameter (col) not used
gourmet/reccard.py:2295: Parameter (p) not used
gourmet/reccard.py:2295: Parameter (path) not used
gourmet/reccard.py:2295: Parameter (tv) not used
gourmet/reccard.py:2304: No class attribute (edit_window) found
gourmet/reccard.py:2309: Local variable (d) not used
gourmet/reccard.py:2313: Parameter (widget) not used
gourmet/reccard.py:2320: Parameter (args) not used
gourmet/reccard.py:2342: (iter) shadows builtin
gourmet/reccard.py:2353: Parameter (args) not used
gourmet/reccard.py:2353: Parameter (cellrenderer) not used
gourmet/reccard.py:2353: Parameter (head) not used
gourmet/reccard.py:2365: (iter) shadows builtin
gourmet/reccard.py:2375: Parameter (colnum) not used
gourmet/reccard.py:2375: Parameter (renderer) not used
gourmet/reccard.py:2379: (iter) shadows builtin
gourmet/reccard.py:2506: Parameter (context) not used
gourmet/reccard.py:2506: Parameter (info) not used
gourmet/reccard.py:2506: Parameter (path) not used
gourmet/reccard.py:2506: Parameter (timestamp) not used
gourmet/reccard.py:2508: (str) shadows builtin
gourmet/reccard.py:2511: (str) shadows builtin
gourmet/reccard.py:2514: (str) shadows builtin
gourmet/reccard.py:2517: (str) shadows builtin
gourmet/reccard.py:2524: (str) shadows builtin
gourmet/reccard.py:2539: Invalid arguments to (__init__), got 1, expected between 3 and 11
gourmet/reccard.py:2541: Parameter (args) not used
gourmet/reccard.py:2552: Invalid arguments to (__init__), got 1, expected between 3 and 11
gourmet/reccard.py:2554: Parameter (args) not used
gourmet/reccard.py:2578: Parameter (path) not used
gourmet/reccard.py:2580: (next) shadows builtin
gourmet/reccard.py:2622: Local variable (density) not used
gourmet/reccard.py:2737: Parameter (args) not used
gourmet/reccard.py:2805: Parameter (path) not used
gourmet/reccard.py:2998: Parameter (dialog) not used
gourmet/reccard.py:3007: Parameter (args) not used
gourmet/reccard.py:3010: Parameter (args) not used
gourmet/reccard.py:3032: (iter) shadows builtin
gourmet/reccard.py:3032: Local variable (iter) not used
gourmet/reccard.py:3084: Parameter (args) not used
gourmet/reccard.py:3093: Parameter (args) not used
gourmet/reccard.py:3141: Module (GourmetRecipeManager) re-imported
gourmet/reccard.py:3150: Parameter (args) not used

gourmet/recindex.py:116: Parameter (args) not used
gourmet/recindex.py:174: Parameter (args) not used
gourmet/recindex.py:188: Using method (search_as_you_type) as an attribute (not invoked)
gourmet/recindex.py:190: Parameter (args) not used
gourmet/recindex.py:209: Parameter (rmodel) not used
gourmet/recindex.py:245: Parameter (args) not used
gourmet/recindex.py:398: Parameter (args) not used
gourmet/recindex.py:400: Using method (search_as_you_type) as an attribute (not invoked)
gourmet/recindex.py:410: Parameter (args) not used
gourmet/recindex.py:432: Parameter (args) not used
gourmet/recindex.py:459: No class attribute (recipe_table) found
gourmet/recindex.py:461: Parameter (args) not used
gourmet/recindex.py:477: Parameter (args) not used
gourmet/recindex.py:502: (iter) shadows builtin
gourmet/recindex.py:509: Parameter (args) not used
gourmet/recindex.py:509: Parameter (colnum) not used
gourmet/recindex.py:509: Parameter (renderer) not used
gourmet/recindex.py:523: (iter) shadows builtin
gourmet/recindex.py:536: Parameter (args) not used
gourmet/recindex.py:536: Parameter (colnum) not used
gourmet/recindex.py:536: Parameter (renderer) not used
gourmet/recindex.py:542: Parameter (widget) not used
gourmet/recindex.py:574: Passing a constant string to getattr, consider direct reference
gourmet/recindex.py:579: Parameter (args) not used
gourmet/recindex.py:579: Parameter (column_number) not used
gourmet/recindex.py:579: Parameter (model) not used
gourmet/recindex.py:611: Parameter (args) not used
gourmet/recindex.py:616: Local variable (selected) not used
gourmet/recindex.py:628: No class attribute (visible) found
gourmet/recindex.py:683: Function return types are inconsistent

gourmet/recipeIdentifier.py:171: Local variable (r) shadows global defined on line 20
gourmet/recipeIdentifier.py:173: Local variable (r) shadows global defined on line 20
gourmet/recipeIdentifier.py:233: Module (gtk) re-imported
gourmet/recipeIdentifier.py:241: Local variable (r) shadows global defined on line 20
gourmet/recipeIdentifier.py:242: Local variable (r) shadows global defined on line 20
gourmet/recipeIdentifier.py:243: Local variable (r) shadows global defined on line 20

gourmet/recipeManager.py:80: Local variable (args) shadows global defined on line 3
gourmet/recipeManager.py:82: Local variable (args) shadows global defined on line 3
gourmet/recipeManager.py:82: Methods (find_all_duplicates, ings_search, joined_search) in RecipeManager need to be overridden in a subclass
gourmet/recipeManager.py:83: Catching a non-Exception object (RecData)
gourmet/recipeManager.py:84: Function return types are inconsistent
gourmet/recipeManager.py:96: Methods (find_all_duplicates, ings_search, joined_search) in RecipeManager need to be overridden in a subclass

gourmet/shopEditor.py:1: NOT PROCESSED UNABLE TO IMPORT

gourmet/shopgui.py:2: Imported module (string) not used
gourmet/shopgui.py:2: Imported module (sys) not used
gourmet/shopgui.py:2: Module (os) re-imported
gourmet/shopgui.py:3: Imported module (reccard) not used
gourmet/shopgui.py:101: No class attribute (rg) found
gourmet/shopgui.py:131: No class attribute (change_category) found
gourmet/shopgui.py:152: Parameter (args) not used
gourmet/shopgui.py:165: Parameter (widget) not used
gourmet/shopgui.py:167: No class attribute (sh) found
gourmet/shopgui.py:177: No class attribute (get_catmodel) found
gourmet/shopgui.py:295: (iter) shadows builtin
gourmet/shopgui.py:331: Parameter (context) not used
gourmet/shopgui.py:340: Parameter (context) not used
gourmet/shopgui.py:340: Parameter (info) not used
gourmet/shopgui.py:340: Parameter (time) not used
gourmet/shopgui.py:340: Parameter (tv) not used
gourmet/shopgui.py:343: Parameter (context) not used
gourmet/shopgui.py:343: Parameter (info) not used
gourmet/shopgui.py:343: Parameter (time) not used
gourmet/shopgui.py:351: (iter) shadows builtin
gourmet/shopgui.py:353: (iter) shadows builtin
gourmet/shopgui.py:359: No class attribute (commit_category_orders) found
gourmet/shopgui.py:362: No class attribute (sh) found
gourmet/shopgui.py:364: No class attribute (sh) found
gourmet/shopgui.py:365: No class attribute (sh) found
gourmet/shopgui.py:366: No class attribute (sh) found
gourmet/shopgui.py:367: No class attribute (sh) found
gourmet/shopgui.py:369: No class attribute (sh) found
gourmet/shopgui.py:383: Parameter (context) not used
gourmet/shopgui.py:383: Parameter (time) not used
gourmet/shopgui.py:386: No class attribute (dragged) found
gourmet/shopgui.py:394: (iter) shadows builtin
gourmet/shopgui.py:397: No class attribute (sh) found
gourmet/shopgui.py:399: Local variable (e) not used
gourmet/shopgui.py:400: No class attribute (message) found
gourmet/shopgui.py:413: No class attribute (lst) found
gourmet/shopgui.py:413: No class attribute (organize_list) found
gourmet/shopgui.py:424: Parameter (args) not used
gourmet/shopgui.py:432: No class attribute (sh) found
gourmet/shopgui.py:436: Parameter (args) not used
gourmet/shopgui.py:443: No class attribute (sh) found
gourmet/shopgui.py:449: No class attribute (sh) found
gourmet/shopgui.py:452: No class attribute (sh) found
gourmet/shopgui.py:463: No class attribute (get_catmodel) found
gourmet/shopgui.py:467: Parameter (args) not used
gourmet/shopgui.py:467: Parameter (menuitem) not used
gourmet/shopgui.py:474: No class attribute (widget) found
gourmet/shopgui.py:477: No class attribute (sh) found
gourmet/shopgui.py:480: No class attribute (setup_popup) found
gourmet/shopgui.py:488: Parameter (args) not used
gourmet/shopgui.py:493: Passing a constant string to getattr, consider direct reference
gourmet/shopgui.py:495: Passing a constant string to getattr, consider direct reference
gourmet/shopgui.py:500: Parameter (args) not used
gourmet/shopgui.py:505: Passing a constant string to getattr, consider direct reference
gourmet/shopgui.py:507: Passing a constant string to getattr, consider direct reference
gourmet/shopgui.py:518: Parameter (model) not used
gourmet/shopgui.py:518: Parameter (path) not used
gourmet/shopgui.py:546: Local variable (get_application) not used
gourmet/shopgui.py:676: Parameter (args) not used
gourmet/shopgui.py:713: Comparisons with True are not necessary and may not work as expected
gourmet/shopgui.py:767: (iter) shadows builtin
gourmet/shopgui.py:773: Parameter (vc) not used
gourmet/shopgui.py:795: Parameter (space_after) not used
gourmet/shopgui.py:795: Parameter (space_before) not used
gourmet/shopgui.py:800: (iter) shadows builtin
gourmet/shopgui.py:812: (iter) shadows builtin
gourmet/shopgui.py:820: Parameter (args) not used
gourmet/shopgui.py:824: Parameter (args) not used
gourmet/shopgui.py:827: Parameter (args) not used
gourmet/shopgui.py:843: Parameter (args) not used
gourmet/shopgui.py:853: Parameter (args) not used
gourmet/shopgui.py:875: Parameter (args) not used
gourmet/shopgui.py:886: Parameter (args) not used
gourmet/shopgui.py:923: (iter) shadows builtin
gourmet/shopgui.py:958: Parameter (args) not used
gourmet/shopgui.py:960: Local variable (crt) not used
gourmet/shopgui.py:961: (iter) shadows builtin

gourmet/shopping.py:327: No global (de) found

gourmet/sound_gst.py:1: NOT PROCESSED UNABLE TO IMPORT

gourmet/sound_windows.py:1: NOT PROCESSED UNABLE TO IMPORT

gourmet/test_plugin_loader.py:1: NOT PROCESSED UNABLE TO IMPORT

gourmet/threadManager.py:94: Parameter (st) not used
gourmet/threadManager.py:129: Local variable (paused_emitted) not used
gourmet/threadManager.py:194: Parameter (thread) not used
gourmet/threadManager.py:198: Parameter (thread) not used
gourmet/threadManager.py:220: Catching a non-Exception object (ThreadManager)
gourmet/threadManager.py:221: Function return types are inconsistent
gourmet/threadManager.py:245: Parameter (dialog) not used
gourmet/threadManager.py:272: Parameter (lbl) not used
gourmet/threadManager.py:272: Parameter (response_id) not used
gourmet/threadManager.py:272: Parameter (thread) not used
gourmet/threadManager.py:311: Parameter (b) not used
gourmet/threadManager.py:317: Parameter (response_id) not used
gourmet/threadManager.py:317: Parameter (thread) not used
gourmet/threadManager.py:330: Parameter (thread) not used
gourmet/threadManager.py:337: Parameter (thread) not used
gourmet/threadManager.py:346: Parameter (thread) not used
gourmet/threadManager.py:352: Parameter (thread) not used
gourmet/threadManager.py:358: Parameter (thread) not used
gourmet/threadManager.py:365: Parameter (args) not used
gourmet/threadManager.py:368: Parameter (args) not used
gourmet/threadManager.py:372: Parameter (args) not used
gourmet/threadManager.py:377: No class attribute (pbtable) found
gourmet/threadManager.py:380: Parameter (button) not used
gourmet/threadManager.py:390: Catching a non-Exception object (ThreadManagerGui)
gourmet/threadManager.py:391: Function return types are inconsistent
gourmet/threadManager.py:394: Module (gtk) re-imported
gourmet/threadManager.py:432: (quit) shadows builtin

gourmet/timeScanner.py:1: NOT PROCESSED UNABLE TO IMPORT

gourmet/timer.py:63: Parameter (args) not used
gourmet/timer.py:69: Parameter (args) not used
gourmet/timer.py:77: Parameter (args) not used
gourmet/timer.py:120: No class attribute (soundComboBox) found
gourmet/timer.py:121: No class attribute (soundComboBox) found
gourmet/timer.py:129: No class attribute (timerDialog) found
gourmet/timer.py:130: No class attribute (timerDialog) found
gourmet/timer.py:131: No class attribute (timerDialog) found
gourmet/timer.py:142: No class attribute (timerDialog) found
gourmet/timer.py:143: No class attribute (mainLabel) found
gourmet/timer.py:149: No class attribute (soundComboBox) found
gourmet/timer.py:159: No class attribute (timerDialog) found
gourmet/timer.py:161: No class attribute (repeatCheckButton) found
gourmet/timer.py:164: No class attribute (timerBox) found
gourmet/timer.py:165: No class attribute (expander1) found
gourmet/timer.py:166: No class attribute (timerFinishedLabel) found
gourmet/timer.py:167: No class attribute (resetTimerButton) found
gourmet/timer.py:168: No class attribute (keepAnnoyingLabel) found
gourmet/timer.py:173: No class attribute (timerDialog) found
gourmet/timer.py:175: Parameter (args) not used
gourmet/timer.py:178: No class attribute (timerFinishedLabel) found
gourmet/timer.py:179: No class attribute (keepAnnoyingLabel) found
gourmet/timer.py:180: No class attribute (timerBox) found
gourmet/timer.py:181: No class attribute (resetTimerButton) found
gourmet/timer.py:182: No class attribute (expander1) found
gourmet/timer.py:184: Parameter (dialog) not used
gourmet/timer.py:190: Parameter (args) not used
gourmet/timer.py:197: No class attribute (timerDialog) found
gourmet/timer.py:198: No class attribute (timerDialog) found
gourmet/timer.py:200: No class attribute (timerDialog) found
gourmet/timer.py:201: No class attribute (timerDialog) found
gourmet/timer.py:203: No class attribute (timerDialog) found
gourmet/timer.py:204: No class attribute (timerDialog) found
gourmet/timer.py:211: Object (td) has no attribute (noteEntry)
gourmet/timer.py:219: Parameter (args) not used

gourmet/version.py:14: (copyright) shadows builtin
gourmet/version.py:46: (license) shadows builtin
```

# Vulture Log (gourmet/*.py)
```
saxon@smithwicks:~/projects/gourmet-dev$ vulture gourmet/*.py
gourmet/__init__.py:8: unused import 'keymanager' (90% confidence)
gourmet/check_encodings.py:35: unused function 'test_encodings' (60% confidence)
gourmet/check_encodings.py:111: unused attribute 'created' (60% confidence)
gourmet/check_encodings.py:114: unused function 'setup_motion_buttons' (60% confidence)
gourmet/check_encodings.py:163: unused variable 'offset' (60% confidence)
gourmet/clockDB.py:122: unused function 'test_like_search' (60% confidence)
gourmet/convert.py:203: unused function 'list_of_cu_tables' (60% confidence)
gourmet/convert.py:261: unused function 'get_all_conversions' (60% confidence)
gourmet/convert.py:530: unused function 'timestring_to_seconds_old' (60% confidence)
gourmet/convert.py:719: unused variable 'NUMBER_END_NO_RANGE_REGEXP' (60% confidence)
gourmet/convert.py:721: unused variable 'NUMBER_MID_NO_RANGE_REGEXP' (60% confidence)
gourmet/convert.py:765: unused variable 'RANGE_MATCHER' (60% confidence)
gourmet/convert.py:823: unused function 'convert_fractions_to_ascii' (60% confidence)
gourmet/convert.py:896: unused variable 'format_string' (60% confidence)
gourmet/convert.py:898: unused variable 'format_string' (60% confidence)
gourmet/convert.py:997: unsatisfiable 'if' condition (100% confidence)
gourmet/convert.py:998: unused class 'InteractiveConverter' (60% confidence)
gourmet/gdebug.py:15: unused function 'debug_decorator' (60% confidence)
gourmet/gglobals.py:36: unreachable code after 'raise' (100% confidence)
gourmet/gglobals.py:68: unused variable 'style_dir' (60% confidence)
gourmet/gglobals.py:112: unused variable 'DEFAULT_ATTR_ORDER' (60% confidence)
gourmet/gglobals.py:124: unused variable 'DEFAULT_TEXT_ATTR_ORDER' (60% confidence)
gourmet/GourmetRecipeManager.py:40: unused import 'rtf_exporter' (90% confidence)
gourmet/GourmetRecipeManager.py:41: unused variable 'rtf' (60% confidence)
gourmet/GourmetRecipeManager.py:44: unused variable 'rtf' (60% confidence)
gourmet/GourmetRecipeManager.py:104: unused variable 'prefname' (60% confidence)
gourmet/GourmetRecipeManager.py:106: unused attribute 'USE_FRACTIONS' (60% confidence)
gourmet/GourmetRecipeManager.py:108: unused attribute 'USE_FRACTIONS' (60% confidence)
gourmet/GourmetRecipeManager.py:119: unused function 'update_splash' (60% confidence)
gourmet/GourmetRecipeManager.py:128: unused function 'show_progress_dialog' (60% confidence)
gourmet/GourmetRecipeManager.py:143: unused attribute 'prog' (60% confidence)
gourmet/GourmetRecipeManager.py:186: unused attribute 'inginfo' (60% confidence)
gourmet/GourmetRecipeManager.py:201: unused function 'update_reccards' (60% confidence)
gourmet/GourmetRecipeManager.py:207: unused function 'go_menu' (60% confidence)
gourmet/GourmetRecipeManager.py:233: unused attribute 'merged_go_menus' (60% confidence)
gourmet/GourmetRecipeManager.py:631: unused function 'set_accel_paths' (60% confidence)
gourmet/GourmetRecipeManager.py:656: unused variable 'user_data' (60% confidence)
gourmet/GourmetRecipeManager.py:672: unused variable 'mask' (60% confidence)
gourmet/GourmetRecipeManager.py:940: unused attribute 'act_on_row_widgets' (60% confidence)
gourmet/GourmetRecipeManager.py:954: unused variable 'prefname' (60% confidence)
gourmet/GourmetRecipeManager.py:969: unused attribute 'hidden' (60% confidence)
gourmet/GourmetRecipeManager.py:1377: unused function 'reset_prog_thr' (60% confidence)
gourmet/ImageExtras.py:20: unused variable 'resised' (60% confidence)
gourmet/ImageExtras.py:30: unused function 'get_image_from_string' (60% confidence)
gourmet/keymanager.py:18: unused variable 'MAX_MATCHES' (60% confidence)
gourmet/keymanager.py:28: unused attribute 'kd' (60% confidence)
gourmet/keymanager.py:53: unused function 'make_regexp_for_strings' (60% confidence)
gourmet/keymanager.py:57: unused function 'regexp_for_all_words' (60% confidence)
gourmet/keymanager.py:87: unused function 'grab_ordered_key_list' (60% confidence)
gourmet/keymanager.py:107: unused function 'get_key_fast' (60% confidence)
gourmet/keymanager.py:236: unused function 'sing_equal' (60% confidence)
gourmet/keymanager.py:242: unused function 'remove_verbs' (60% confidence)
gourmet/keymanager.py:264: unused class 'KeyDictionary' (60% confidence)
gourmet/keymanager.py:276: unused function 'srt_by_2nd' (60% confidence)
gourmet/keymanager.py:286: unused variable 'kvw' (60% confidence)
gourmet/keymanager.py:324: unused function 'get_keymanager' (60% confidence)
gourmet/keymanager.py:332: unused function 'timef' (60% confidence)
gourmet/keymanager.py:340: unused variable 'fkm' (60% confidence)
gourmet/OptionParser.py:45: unused attribute 'argv' (60% confidence)
gourmet/plugin.py:59: unused class 'ImportManagerPlugin' (60% confidence)
gourmet/plugin.py:65: unused variable 'url_needs_login_patterns' (60% confidence)
gourmet/plugin.py:76: unused class 'ImporterPlugin' (60% confidence)
gourmet/plugin.py:80: unused variable 'ask_user_for_source' (60% confidence)
gourmet/plugin.py:83: unused variable 'patterns' (60% confidence)
gourmet/plugin.py:84: unused variable 'mimetypes' (60% confidence)
gourmet/plugin.py:104: unused function 'test_url' (60% confidence)
gourmet/plugin.py:110: unused function 'get_web_importer' (60% confidence)
gourmet/plugin.py:118: unused class 'ExporterPlugin' (60% confidence)
gourmet/plugin.py:122: unused variable 'single_completed_string' (60% confidence)
gourmet/plugin.py:123: unused variable 'filetype_desc' (60% confidence)
gourmet/plugin.py:124: unused variable 'saveas_filters' (60% confidence)
gourmet/plugin.py:125: unused variable 'saveas_single_filters' (60% confidence)
gourmet/plugin.py:133: unused function 'get_multiple_exporter' (60% confidence)
gourmet/plugin.py:136: unused function 'do_single_export' (60% confidence)
gourmet/plugin.py:139: unused function 'run_extra_prefs_dialog' (60% confidence)
gourmet/plugin.py:142: unused function 'get_default_prefs' (60% confidence)
gourmet/plugin.py:145: unused class 'BaseExporterPlugin' (60% confidence)
gourmet/plugin.py:153: unused variable 'ATTR' (60% confidence)
gourmet/plugin.py:168: unused function 'add_field' (60% confidence)
gourmet/plugin.py:217: unused class 'BaseExporterMultiRecPlugin' (60% confidence)
gourmet/plugin.py:226: unused class 'DatabasePlugin' (60% confidence)
gourmet/plugin.py:269: unused function 'update_version' (60% confidence)
gourmet/plugin.py:269: unused variable 'gourmet_stored' (60% confidence)
gourmet/plugin.py:269: unused variable 'plugin_stored' (60% confidence)
gourmet/plugin.py:270: unused variable 'gourmet_current' (60% confidence)
gourmet/plugin.py:270: unused variable 'plugin_current' (60% confidence)
gourmet/plugin.py:393: unused function 'add_tab' (60% confidence)
gourmet/plugin.py:401: unused class 'PluginPlugin' (60% confidence)
gourmet/plugin.py:421: unused class 'RecDisplayModule' (60% confidence)
gourmet/plugin.py:484: unused variable 'typ' (60% confidence)
gourmet/plugin.py:563: unused class 'PrinterPlugin' (60% confidence)
gourmet/plugin.py:566: unused variable 'SimpleWriter' (60% confidence)
gourmet/plugin.py:569: unused variable 'simpleWriterPriority' (60% confidence)
gourmet/plugin.py:570: unused variable 'RecWriter' (60% confidence)
gourmet/plugin.py:571: unused variable 'recWriterPriority' (60% confidence)
gourmet/plugin_loader.py:371: unused function 'get_plugin_by_module' (60% confidence)
gourmet/plugin_loader.py:401: unused class 'TestPlugin' (60% confidence)
gourmet/prefsGui.py:17: unused variable 'SHOP_PAGE' (60% confidence)
gourmet/reccard.py:16: unused import 'timeEntry' (90% confidence)
gourmet/reccard.py:665: unused variable 'lbl' (60% confidence)
gourmet/reccard.py:761: unused function 'create_ing_alist' (60% confidence)
gourmet/reccard.py:850: unused attribute 'page_specific_handlers' (60% confidence)
gourmet/reccard.py:1389: unused attribute 'db_prop' (60% confidence)
gourmet/reccard.py:1402: unused attribute 'db_prop' (60% confidence)
gourmet/reccard.py:1625: unused attribute 'images' (60% confidence)
gourmet/reccard.py:1654: unused attribute 'db_prop' (60% confidence)
gourmet/reccard.py:1699: unused variable 'ING_COL' (60% confidence)
gourmet/reccard.py:1700: unused variable 'AMT_COL' (60% confidence)
gourmet/reccard.py:1701: unused variable 'UNIT_COL' (60% confidence)
gourmet/reccard.py:1703: unused variable 'OPTIONAL_COL' (60% confidence)
gourmet/reccard.py:1760: unused variable 'undoable' (60% confidence)
gourmet/reccard.py:1804: unused variable 'shop_cat' (60% confidence)
gourmet/reccard.py:1806: unused variable 'undoable' (60% confidence)
gourmet/reccard.py:1819: unused variable 'shop_cat' (60% confidence)
gourmet/reccard.py:2278: unused function 'my_isearch' (60% confidence)
gourmet/reccard.py:2339: unused variable 'cellrenderer' (60% confidence)
gourmet/reccard.py:2505: unused variable 'info' (60% confidence)
gourmet/reccard.py:2880: unused attribute 'manually' (60% confidence)
gourmet/reccard.py:2910: unused function 'change_key' (60% confidence)
gourmet/reccard.py:2931: unused function 'disconnect_manually' (60% confidence)
gourmet/reccard.py:2932: unused attribute 'manually' (60% confidence)
gourmet/reccard.py:2935: unused function 'reconnect_manually' (60% confidence)
gourmet/reccard.py:2936: unused attribute 'manually' (60% confidence)
gourmet/reccard.py:3086: unused attribute '_in_update_from_yield' (60% confidence)
gourmet/reccard.py:3091: unused attribute '_in_update_from_yield' (60% confidence)
gourmet/reccard.py:3118: unused import 'pdb' (90% confidence)
gourmet/reccard.py:3128: unsatisfiable 'if' condition (100% confidence)
gourmet/recindex.py:72: unused attribute 'SEARCH_MENU_KEY' (60% confidence)
gourmet/recindex.py:77: unused attribute 'srchLimitClearButton' (60% confidence)
gourmet/recindex.py:570: unused variable 'column_number' (60% confidence)
gourmet/recindex.py:624: unused function 'visibility_fun' (60% confidence)
gourmet/recindex.py:663: unused attribute 'made_categories' (60% confidence)
gourmet/recindex.py:665: unused function '_get_slice_' (60% confidence)
gourmet/recipeIdentifier.py:24: unused variable 'ING_FIELDS' (60% confidence)
gourmet/recipeIdentifier.py:26: unused variable 'STANDARD_UNITS' (60% confidence)
gourmet/recipeIdentifier.py:73: unused function 'hash_recipe' (60% confidence)
gourmet/recipeIdentifier.py:161: unused function 'diff_ings' (60% confidence)
gourmet/recipeIdentifier.py:184: unused function 'merge_recipes' (60% confidence)
gourmet/recipeIdentifier.py:232: unused function 'show_ing_diff' (60% confidence)
gourmet/recipeIdentifier.py:254: unused variable 'r1' (60% confidence)
gourmet/recipeIdentifier.py:255: unused variable 'r2' (60% confidence)
gourmet/recipeManager.py:53: unused class 'SimpleCLI' (60% confidence)
gourmet/shopEditor.py:180: unused attribute 'changed' (60% confidence)
gourmet/shopEditor.py:183: unused attribute 'changed' (60% confidence)
gourmet/shopEditor.py:252: unused function 'catBottomCB' (60% confidence)
gourmet/shopEditor.py:257: unused variable 'ke' (60% confidence)
gourmet/shopgui.py:340: unused variable 'info' (60% confidence)
gourmet/shopgui.py:341: unused attribute 'drag_selection' (60% confidence)
gourmet/shopgui.py:343: unused variable 'info' (60% confidence)
gourmet/shopgui.py:467: unused function 'add_sel_to_newcat' (60% confidence)
gourmet/shopgui.py:467: unused variable 'menuitem' (60% confidence)
gourmet/shopgui.py:773: unused variable 'vc' (60% confidence)
gourmet/shopgui.py:795: unused variable 'space_after' (60% confidence)
gourmet/shopgui.py:795: unused variable 'space_before' (60% confidence)
gourmet/shopgui.py:960: unused variable 'crt' (60% confidence)
gourmet/shopgui.py:982: unused class 'TestIngredientAndPantryList' (60% confidence)
gourmet/shopping.py:118: unused function 'ing_to_string' (60% confidence)
gourmet/shopping.py:128: unused function 'pretty_print' (60% confidence)
gourmet/shopping.py:200: unsatisfiable 'if' condition (100% confidence)
gourmet/shopping.py:213: unused function 'get_porg_categories' (60% confidence)
gourmet/shopping.py:220: unused function 'add_org_itm' (60% confidence)
gourmet/shopping.py:417: unused class 'ShopperTestCase' (60% confidence)
gourmet/shopping.py:418: unused function 'testAddition' (60% confidence)
gourmet/shopping.py:425: unused function 'testUnitConversion' (60% confidence)
gourmet/shopping.py:436: unused function 'testRangeAddition' (60% confidence)
gourmet/sound_gst.py:14: unused function 'stop_play' (60% confidence)
gourmet/sound_pyglet.py:11: unused function 'stop_play' (60% confidence)
gourmet/sound_windows.py:10: unused function 'stop_play' (60% confidence)
gourmet/test_convert.py:9: unused function 'testEqual' (60% confidence)
gourmet/test_convert.py:12: unused function 'testDensity' (60% confidence)
gourmet/test_convert.py:16: unused function 'testReadability' (60% confidence)
gourmet/test_convert.py:20: unused function 'testAdjustments' (60% confidence)
gourmet/test_convert.py:24: unused function 'testIntegerRounding' (60% confidence)
gourmet/test_convert.py:27: unused function 'testFractionGenerator' (60% confidence)
gourmet/test_convert.py:34: unused function 'testFractToFloat' (60% confidence)
gourmet/test_plugin_loader.py:23: unused function 'testDefaultPlugins' (60% confidence)
gourmet/test_plugin_loader.py:30: unused function 'testAvailablePlugins' (60% confidence)
gourmet/threadManager.py:80: unused attribute 'done' (60% confidence)
gourmet/threadManager.py:88: unused function 'connect_subthread' (60% confidence)
gourmet/threadManager.py:108: unused attribute 'done' (60% confidence)
gourmet/threadManager.py:129: unused variable 'paused_emitted' (60% confidence)
gourmet/threadManager.py:249: unused function 'importer_thread_done' (60% confidence)
gourmet/threadManager.py:272: unused variable 'lbl' (60% confidence)
gourmet/threadManager.py:368: unused function 'delete_event_cb' (60% confidence)
gourmet/timer.py:132: unused attribute 'note' (60% confidence)
gourmet/timer.py:139: unused attribute 'note' (60% confidence)
gourmet/timeScanner.py:45: unused function 'make_buffer' (60% confidence)
gourmet/timeScanner.py:48: unused function 'follow_if_link' (60% confidence)
gourmet/timeScanner.py:48: unused variable 'text_view' (60% confidence)
gourmet/Undo.py:460: unused class 'MultipleUndoLists' (60% confidence)
gourmet/Undo.py:469: unused attribute 'signal' (60% confidence)
gourmet/Undo.py:546: unused function 'switch_context' (60% confidence)
gourmet/Undo.py:566: unused attribute 'step_increment' (60% confidence)
gourmet/Undo.py:567: unused attribute 'page_increment' (60% confidence)
gourmet/version.py:18: unused variable 'long_description' (60% confidence)
gourmet/version.py:30: unused variable 'author' (60% confidence)
gourmet/version.py:31: unused variable 'author_email' (60% confidence)
gourmet/version.py:32: unused variable 'maintainer' (60% confidence)
gourmet/version.py:33: unused variable 'maintainer_email' (60% confidence)
gourmet/version.py:46: unused variable 'license' (60% confidence)
```
# Pyflakes Log (gourmet/*.py)
```
saxon@smithwicks:~/projects/gourmet-dev$ pyflakes gourmet/*.py
gourmet/check_encodings.py:163: local variable 'offset' is assigned to but never used
gourmet/convert.py:881: local variable 'flag' is assigned to but never used
gourmet/convert.py:898: local variable 'format_string' is assigned to but never used
gourmet/gdebug.py:62: local variable 'line' is assigned to but never used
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
gourmet/ImageExtras.py:20: local variable 'resised' is assigned to but never used
gourmet/__init__.py:5: 'gglobals' imported but unused
gourmet/__init__.py:6: 'defaults.defaults' imported but unused
gourmet/__init__.py:7: 'convert' imported but unused
gourmet/__init__.py:8: 'keymanager' imported but unused
gourmet/__init__.py:9: 'shopping' imported but unused
gourmet/__init__.py:10: 'os.path' imported but unused
gourmet/__init__.py:11: 'ImageExtras' imported but unused
gourmet/keymanager.py:1: 'sys' imported but unused
gourmet/keymanager.py:54: local variable 'ret' is assigned to but never used
gourmet/keymanager.py:286: local variable 'kvw' is assigned to but never used
gourmet/plugin_loader.py:4: 'gobject' imported but unused
gourmet/plugin_loader.py:162: import 'plugin' from line 5 shadowed by loop variable
gourmet/plugin_loader.py:177: import 'plugin' from line 5 shadowed by loop variable
gourmet/prefsGui.py:254: 'sys' imported but unused
gourmet/profileImport.py:2: 'unittest' imported but unused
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
gourmet/recindex.py:617: local variable 'selected' is assigned to but never used
gourmet/recipeIdentifier.py:17: 'gglobals.INT_REC_ATTRS' imported but unused
gourmet/recipeIdentifier.py:233: redefinition of unused 'gtk' from line 252
gourmet/recipeIdentifier.py:252: 'gtk' imported but unused
gourmet/recipeManager.py:1: 'gettext.gettext as _' imported but unused
gourmet/recipeManager.py:5: 'gtk_extras.dialog_extras as de' imported but unused
gourmet/shopEditor.py:16: undefined name 'os'
gourmet/shopEditor.py:67: undefined name 'self'
gourmet/shopEditor.py:68: undefined name 'self'
gourmet/shopEditor.py:69: undefined name 'self'
gourmet/shopEditor.py:72: undefined name 'self'
gourmet/shopEditor.py:73: undefined name 'self'
gourmet/shopEditor.py:74: undefined name 'self'
gourmet/shopEditor.py:82: undefined name 'self'
gourmet/shopEditor.py:83: undefined name 'self'
gourmet/shopEditor.py:205: local variable 'id' is assigned to but never used
gourmet/shopgui.py:2: 'string' imported but unused
gourmet/shopgui.py:2: 'sys' imported but unused
gourmet/shopgui.py:2: 'pango' imported but unused
gourmet/shopgui.py:3: 'reccard' imported but unused
gourmet/shopgui.py:4: 'gtk_extras.mnemonic_manager' imported but unused
gourmet/shopgui.py:399: local variable 'e' is assigned to but never used
gourmet/shopgui.py:546: 'GourmetRecipeManager.get_application' imported but unused
gourmet/shopgui.py:960: local variable 'crt' is assigned to but never used
gourmet/shopping.py:327: undefined name 'de'
gourmet/threadManager.py:129: local variable 'paused_emitted' is assigned to but never used
gourmet/threadManager.py:394: redefinition of unused 'gtk' from line 30
gourmet/timeScanner.py:7: 'xml.sax.saxutils' imported but unused
gourmet/timeScanner.py:68: redefinition of unused 'gtk' from line 4
gourmet/Undo.py:559: redefinition of unused 'gtk' from line 1
```