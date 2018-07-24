# Rough todo list and log of work in progress ...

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
* `pychecker`
* `vulture`
* `pyflakes`
* `autoflake`
* `isort`
* `pep8radius`
* `pygi-convert.sh`

## Step 1: Clean-up Code
1. Ensure there is a newline after the hashbang line `#!/usr/bin/env python`
* `grep -rl '\#!\/usr\/bin\/env python' gourmet | xargs sed -i 's/\#!\/usr\/bin\/env python/\#!\/usr\/bin\/env python\n/g'`
* Files changed: 
`shopgui.py`, `recindex.py`, `reccard.py`, `prefs.py`, `Optionparser.py` and `GourmetRecipeManager.py`
2. Run `vulture` to detect dead code. Manually inspect code and remove dead PyGTK code.
1. Run `pyflakes` to find unused imports and undefined variable. Manually inspect code and remove unused PyGTK variables or arguments.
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
1. [Stackoverflow Answer](https://stackoverflow.com/questions/8783670/pango-attributes-with-pygobject)
* Method override_font is deprecated, CSS should be used as described here --> [gtk_widget_override_font ()](https://developer.gnome.org/gtk3/stable/GtkWidget.html#gtk-widget-override-font)

* Here's a method to do it.
```
def set_global_styles(self, editor_widget):
    pango_context = editor_widget.create_pango_context()
    font_description = pango_context.get_font_description()
    increase = 14 #pt 14
    font_size = 1024*increase
    font_description.set_size(font_size)
    editor_widget.override_font(font_description)
```
* References
* [Pango context set font description](http://www.pygtk.org/docs/pygtk/class-pangocontext.html#method-pangocontext--set-font-description)
* [Pango font description](http://www.pygtk.org/docs/pygtk/class-pangofontdescription.html#method-pangofontdescription--set-size)
* [Pango fonts in gtk](http://developer.gnome.org/pango/stable/pango-Fonts.html#pango-font-description-new())
* [Pango layout](http://developer.gnome.org/pango/stable/pango-Layout-Objects.html#pango-layout-new)
* [GtkWidget inherited by text editors](http://developer.gnome.org/gtk3/3.2/GtkWidget.html#gtk-widget-override-font)

# Static Analysis Log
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
    File "gourmet/GourmetRecipeManager.py", line 17, in <module>()
      import prefs, prefsGui, shopgui, reccard
    File "gourmet/shopgui.py", line 4, in <module>()
      import recipeManager, convert, reccard, prefs
    File "gourmet/reccard.py", line 14, in <module>()
      from recindex import RecIndex
    File "gourmet/recindex.py", line 7, in <module>()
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

gourmet/GourmetRecipeManager.py:3: Imported module (string) not used
gourmet/GourmetRecipeManager.py:3: Module (os) re-imported
gourmet/GourmetRecipeManager.py:18: Imported module (exporters) not used
gourmet/GourmetRecipeManager.py:41: Using import and from ... import for (exporters)
gourmet/GourmetRecipeManager.py:90: Parameter (args) not used
gourmet/GourmetRecipeManager.py:100: No class attribute (forget_remembered_optional_ingredients) found
gourmet/GourmetRecipeManager.py:105: Parameter (args) not used
gourmet/GourmetRecipeManager.py:105: Parameter (p) not used
gourmet/GourmetRecipeManager.py:105: Parameter (prefname) not used
gourmet/GourmetRecipeManager.py:136: No class attribute (app) found
gourmet/GourmetRecipeManager.py:137: No class attribute (pause_cb) found
gourmet/GourmetRecipeManager.py:138: No class attribute (stop_cb) found
gourmet/GourmetRecipeManager.py:141: Modifying parameter (progress_dialog_kwargs) with a default value may have unexpected consequences
gourmet/GourmetRecipeManager.py:153: Invalid arguments to (setattr), got 2, expected 3
gourmet/GourmetRecipeManager.py:153: Parameter (args) not used
gourmet/GourmetRecipeManager.py:215: No class attribute (app) found
gourmet/GourmetRecipeManager.py:215: Parameter (args) not used
gourmet/GourmetRecipeManager.py:322: No class attribute (rg) found
gourmet/GourmetRecipeManager.py:324: No class attribute (rg) found
gourmet/GourmetRecipeManager.py:326: No class attribute (rg) found
gourmet/GourmetRecipeManager.py:328: No class attribute (rg) found
gourmet/GourmetRecipeManager.py:348: Parameter (args) not used
gourmet/GourmetRecipeManager.py:419: Parameter (args) not used
gourmet/GourmetRecipeManager.py:430: No class attribute (exportXML) found
gourmet/GourmetRecipeManager.py:434: No class attribute (message) found
gourmet/GourmetRecipeManager.py:435: No class attribute (loader) found
gourmet/GourmetRecipeManager.py:443: No class attribute (app) found
gourmet/GourmetRecipeManager.py:474: No global (use_threads) found
gourmet/GourmetRecipeManager.py:475: No class attribute (_threads) found
gourmet/GourmetRecipeManager.py:555: Parameter (dialog) not used
gourmet/GourmetRecipeManager.py:565: Parameter (args) not used
gourmet/GourmetRecipeManager.py:584: Parameter (args) not used
gourmet/GourmetRecipeManager.py:601: Parameter (args) not used
gourmet/GourmetRecipeManager.py:605: Parameter (args) not used
gourmet/GourmetRecipeManager.py:626: (iter) shadows builtin
gourmet/GourmetRecipeManager.py:657: Parameter (dialog) not used
gourmet/GourmetRecipeManager.py:657: Parameter (user_data) not used
gourmet/GourmetRecipeManager.py:681: Object (splash) has no attribute (label)
gourmet/GourmetRecipeManager.py:682: Object (splash) has no attribute (label)
gourmet/GourmetRecipeManager.py:683: Object (splash) has no attribute (label)
gourmet/GourmetRecipeManager.py:689: Object (splash) has no attribute (label)
gourmet/GourmetRecipeManager.py:690: Object (splash) has no attribute (label)
gourmet/GourmetRecipeManager.py:702: Local variable (r) not used
gourmet/GourmetRecipeManager.py:702: Object (splash) has no attribute (label)
gourmet/GourmetRecipeManager.py:703: Catching a non-Exception object (RecGui)
gourmet/GourmetRecipeManager.py:726: Parameter (args) not used
gourmet/GourmetRecipeManager.py:728: No class attribute (get_selected_recs_from_rec_tree) found
gourmet/GourmetRecipeManager.py:731: No class attribute (rd) found
gourmet/GourmetRecipeManager.py:733: No class attribute (app) found
gourmet/GourmetRecipeManager.py:734: No class attribute (prefs) found
gourmet/GourmetRecipeManager.py:737: Parameter (args) not used
gourmet/GourmetRecipeManager.py:738: No class attribute (app) found
gourmet/GourmetRecipeManager.py:738: No class attribute (importManager) found
gourmet/GourmetRecipeManager.py:740: Parameter (args) not used
gourmet/GourmetRecipeManager.py:741: No class attribute (importManager) found
gourmet/GourmetRecipeManager.py:741: No class attribute (window) found
gourmet/GourmetRecipeManager.py:747: No class attribute (rd) found
gourmet/GourmetRecipeManager.py:749: No class attribute (get_selected_recs_from_rec_tree) found
gourmet/GourmetRecipeManager.py:752: No class attribute (prefs) found
gourmet/GourmetRecipeManager.py:753: No class attribute (set_progress_thr) found
gourmet/GourmetRecipeManager.py:754: No class attribute (app) found
gourmet/GourmetRecipeManager.py:763: Parameter (args) not used
gourmet/GourmetRecipeManager.py:765: No class attribute (get_selected_recs_from_rec_tree) found
gourmet/GourmetRecipeManager.py:775: No class attribute (app) found
gourmet/GourmetRecipeManager.py:784: No class attribute (app) found
gourmet/GourmetRecipeManager.py:788: No class attribute (prefs) found
gourmet/GourmetRecipeManager.py:788: No class attribute (rd) found
gourmet/GourmetRecipeManager.py:788: No class attribute (sl) found
gourmet/GourmetRecipeManager.py:789: No class attribute (sl) found
gourmet/GourmetRecipeManager.py:790: No class attribute (sl) found
gourmet/GourmetRecipeManager.py:792: Parameter (args) not used
gourmet/GourmetRecipeManager.py:793: No class attribute (get_selected_recs_from_rec_tree) found
gourmet/GourmetRecipeManager.py:824: No class attribute (rd) found
gourmet/GourmetRecipeManager.py:829: No class attribute (rd) found
gourmet/GourmetRecipeManager.py:831: No class attribute (rd) found
gourmet/GourmetRecipeManager.py:832: No class attribute (rmodel) found
gourmet/GourmetRecipeManager.py:836: No class attribute (update_attribute_models) found
gourmet/GourmetRecipeManager.py:947: Parameter (args) not used
gourmet/GourmetRecipeManager.py:955: Parameter (prefname) not used
gourmet/GourmetRecipeManager.py:984: Comparisons with False are not necessary and may not work as expected
gourmet/GourmetRecipeManager.py:984: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1038: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1038: Parameter (tv) not used
gourmet/GourmetRecipeManager.py:1108: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1140: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1174: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1184: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1194: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1196: Methods (rec_tree_select_rec) in RecTrash need to be overridden in a subclass
gourmet/GourmetRecipeManager.py:1201: Parameter (widget) not used
gourmet/GourmetRecipeManager.py:1207: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1207: Parameter (kwargs) not used
gourmet/GourmetRecipeManager.py:1279: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1279: Parameter (model) not used
gourmet/GourmetRecipeManager.py:1311: No global (gt) found
gourmet/GourmetRecipeManager.py:1320: Parameter (button) not used
gourmet/GourmetRecipeManager.py:1355: No class attribute (pauseid) found
gourmet/GourmetRecipeManager.py:1356: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1358: No class attribute (pauseid) found
gourmet/GourmetRecipeManager.py:1362: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1370: No class attribute (lock) found
gourmet/GourmetRecipeManager.py:1395: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1397: Overridden method (quit) doesn't match signature in class (GourmetRecipeManager.GourmetApplication)
gourmet/GourmetRecipeManager.py:1397: Parameter (args) not used
gourmet/GourmetRecipeManager.py:1405: Catching a non-Exception object (RecGui)
gourmet/GourmetRecipeManager.py:1406: Function return types are inconsistent
gourmet/GourmetRecipeManager.py:1410: Module (os.path) re-imported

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

gourmet/gtk_extras/WidgetSaver.py:113: No class attribute (prefs) found
gourmet/gtk_extras/WidgetSaver.py:120: No class attribute (prefs) found
gourmet/gtk_extras/WidgetSaver.py:138: Parameter (args) not used

gourmet/gtk_extras/dialog_extras.py:92: Parameter (dialog) not used
gourmet/gtk_extras/dialog_extras.py:92: Parameter (params) not used
gourmet/gtk_extras/dialog_extras.py:134: Parameter (args) not used
gourmet/gtk_extras/dialog_extras.py:138: Parameter (args) not used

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

gourmet/prefs.py:87: Catching a non-Exception object (Prefs)
gourmet/prefs.py:88: Function return types are inconsistent

gourmet/prefsGui.py:86: Parameter (args) not used
gourmet/prefsGui.py:136: Parameter (args) not used
gourmet/prefsGui.py:174: Parameter (args) not used

gourmet/profileImport.py:1: NOT PROCESSED UNABLE TO IMPORT

gourmet/reccard.py:9: Module (Image) re-imported
gourmet/reccard.py:63: Using import and from ... import for (GourmetRecipeManager)
gourmet/reccard.py:111: Parameter (args) not used
gourmet/reccard.py:225: Parameter (args) not used
gourmet/reccard.py:246: Statement appears to have no effect
gourmet/reccard.py:257: Parameter (args) not used
gourmet/reccard.py:399: Parameter (args) not used
gourmet/reccard.py:408: Parameter (args) not used
gourmet/reccard.py:410: Local variable (shopgui) not used
gourmet/reccard.py:527: No class attribute (yield_unitDisplay) found
gourmet/reccard.py:537: No class attribute (yieldsDisplay) found
gourmet/reccard.py:538: No class attribute (yieldsDisplayLabel) found
gourmet/reccard.py:549: No class attribute (yieldsDisplay) found
gourmet/reccard.py:550: No class attribute (yieldsDisplayLabel) found
gourmet/reccard.py:559: No class attribute (titleDisplay) found
gourmet/reccard.py:564: No class attribute (linkDisplay) found
gourmet/reccard.py:571: No class attribute (linkDisplayLabel) found
gourmet/reccard.py:573: Parameter (args) not used
gourmet/reccard.py:574: Local variable (opt) not used
gourmet/reccard.py:591: Parameter (args) not used
gourmet/reccard.py:594: Parameter (args) not used
gourmet/reccard.py:611: Parameter (args) not used
gourmet/reccard.py:615: No class attribute (saveEditsCB) found
gourmet/reccard.py:623: Parameter (args) not used
gourmet/reccard.py:633: Parameter (val) not used
gourmet/reccard.py:636: No class attribute (yield_unitDisplay) found
gourmet/reccard.py:640: No class attribute (yield_unitDisplay) found
gourmet/reccard.py:642: No class attribute (yield_unitDisplay) found
gourmet/reccard.py:657: No global (gt) found
gourmet/reccard.py:659: No class attribute (hide_progress_dialog) found
gourmet/reccard.py:671: Parameter (ib) not used
gourmet/reccard.py:671: Parameter (lbl) not used
gourmet/reccard.py:671: Parameter (response_id) not used
gourmet/reccard.py:671: Parameter (url) not used
gourmet/reccard.py:745: No class attribute (nutritionLabel) found
gourmet/reccard.py:764: No class attribute (get_current_rec) found
gourmet/reccard.py:770: Parameter (widg) not used
gourmet/reccard.py:781: No class attribute (display_window) found
gourmet/reccard.py:832: Base class (gtk_extras.WidgetSaver.WidgetPrefs) __init__() not called
gourmet/reccard.py:943: Parameter (module) not used
gourmet/reccard.py:990: Parameter (args) not used
gourmet/reccard.py:1022: Parameter (args) not used
gourmet/reccard.py:1044: Parameter (args) not used
gourmet/reccard.py:1062: Parameter (args) not used
gourmet/reccard.py:1066: Parameter (args) not used
gourmet/reccard.py:1069: Parameter (args) not used
gourmet/reccard.py:1089: Parameter (args) not used
gourmet/reccard.py:1093: Parameter (args) not used
gourmet/reccard.py:1151: Parameter (args) not used
gourmet/reccard.py:1174: Parameter (args) not used
gourmet/reccard.py:1232: Parameter (args) not used
gourmet/reccard.py:1241: Parameter (args) not used
gourmet/reccard.py:1241: Parameter (cb) not used
gourmet/reccard.py:1241: Parameter (data) not used
gourmet/reccard.py:1244: Parameter (args) not used
gourmet/reccard.py:1273: No class attribute (action_groups) found
gourmet/reccard.py:1301: Parameter (args) not used
gourmet/reccard.py:1309: Parameter (args) not used
gourmet/reccard.py:1317: Parameter (args) not used
gourmet/reccard.py:1318: Local variable (text) not used
gourmet/reccard.py:1429: Methods (get_text) in Undo.UndoableEntry need to be overridden in a subclass
gourmet/reccard.py:1448: Methods (get_text) in Undo.UndoableEntry need to be overridden in a subclass
gourmet/reccard.py:1568: Parameter (args) not used
gourmet/reccard.py:1583: Parameter (args) not used
gourmet/reccard.py:1644: No class attribute (action_groups) found
gourmet/reccard.py:1656: No class attribute (label) found
gourmet/reccard.py:1660: No class attribute (label) found
gourmet/reccard.py:1662: No class attribute (history) found
gourmet/reccard.py:1667: No class attribute (re) found
gourmet/reccard.py:1676: No class attribute (emit) found
gourmet/reccard.py:1743: (iter) shadows builtin
gourmet/reccard.py:1751: (iter) shadows builtin
gourmet/reccard.py:1753: (iter) shadows builtin
gourmet/reccard.py:1755: (iter) shadows builtin
gourmet/reccard.py:1756: (iter) shadows builtin
gourmet/reccard.py:1760: Parameter (undoable) not used
gourmet/reccard.py:1767: (iter) shadows builtin
gourmet/reccard.py:1794: Parameter (args) not used
gourmet/reccard.py:1799: Parameter (ingkey) not used
gourmet/reccard.py:1799: Parameter (refid) not used
gourmet/reccard.py:1799: Parameter (shop_cat) not used
gourmet/reccard.py:1799: Parameter (undoable) not used
gourmet/reccard.py:1819: Parameter (shop_cat) not used
gourmet/reccard.py:1839: (iter) shadows builtin
gourmet/reccard.py:1872: Modifying parameter (children_iters) with a default value may have unexpected consequences
gourmet/reccard.py:1922: Parameter (args) not used
gourmet/reccard.py:1976: (iter) shadows builtin
gourmet/reccard.py:2062: (next) shadows builtin
gourmet/reccard.py:2074: (iter) shadows builtin
gourmet/reccard.py:2150: (iter) shadows builtin
gourmet/reccard.py:2273: No class attribute (ss) found
gourmet/reccard.py:2273: Parameter (args) not used
gourmet/reccard.py:2279: Parameter (col) not used
gourmet/reccard.py:2279: Parameter (data) not used
gourmet/reccard.py:2296: Parameter (col) not used
gourmet/reccard.py:2296: Parameter (p) not used
gourmet/reccard.py:2296: Parameter (path) not used
gourmet/reccard.py:2296: Parameter (tv) not used
gourmet/reccard.py:2305: No class attribute (edit_window) found
gourmet/reccard.py:2310: Local variable (d) not used
gourmet/reccard.py:2314: Parameter (widget) not used
gourmet/reccard.py:2321: Parameter (args) not used
gourmet/reccard.py:2343: (iter) shadows builtin
gourmet/reccard.py:2354: Parameter (args) not used
gourmet/reccard.py:2354: Parameter (cellrenderer) not used
gourmet/reccard.py:2354: Parameter (head) not used
gourmet/reccard.py:2366: (iter) shadows builtin
gourmet/reccard.py:2376: Parameter (colnum) not used
gourmet/reccard.py:2376: Parameter (renderer) not used
gourmet/reccard.py:2380: (iter) shadows builtin
gourmet/reccard.py:2507: Parameter (context) not used
gourmet/reccard.py:2507: Parameter (info) not used
gourmet/reccard.py:2507: Parameter (path) not used
gourmet/reccard.py:2507: Parameter (timestamp) not used
gourmet/reccard.py:2509: (str) shadows builtin
gourmet/reccard.py:2512: (str) shadows builtin
gourmet/reccard.py:2515: (str) shadows builtin
gourmet/reccard.py:2518: (str) shadows builtin
gourmet/reccard.py:2525: (str) shadows builtin
gourmet/reccard.py:2540: Invalid arguments to (__init__), got 1, expected between 3 and 11
gourmet/reccard.py:2542: Parameter (args) not used
gourmet/reccard.py:2553: Invalid arguments to (__init__), got 1, expected between 3 and 11
gourmet/reccard.py:2555: Parameter (args) not used
gourmet/reccard.py:2579: Parameter (path) not used
gourmet/reccard.py:2581: (next) shadows builtin
gourmet/reccard.py:2623: Local variable (density) not used
gourmet/reccard.py:2738: Parameter (args) not used
gourmet/reccard.py:2806: Parameter (path) not used
gourmet/reccard.py:2999: Parameter (dialog) not used
gourmet/reccard.py:3008: Parameter (args) not used
gourmet/reccard.py:3011: Parameter (args) not used
gourmet/reccard.py:3033: (iter) shadows builtin
gourmet/reccard.py:3033: Local variable (iter) not used
gourmet/reccard.py:3085: Parameter (args) not used
gourmet/reccard.py:3094: Parameter (args) not used
gourmet/reccard.py:3142: Module (GourmetRecipeManager) re-imported
gourmet/reccard.py:3151: Parameter (args) not used

gourmet/recindex.py:117: Parameter (args) not used
gourmet/recindex.py:175: Parameter (args) not used
gourmet/recindex.py:189: Using method (search_as_you_type) as an attribute (not invoked)
gourmet/recindex.py:191: Parameter (args) not used
gourmet/recindex.py:210: Parameter (rmodel) not used
gourmet/recindex.py:246: Parameter (args) not used
gourmet/recindex.py:399: Parameter (args) not used
gourmet/recindex.py:401: Using method (search_as_you_type) as an attribute (not invoked)
gourmet/recindex.py:411: Parameter (args) not used
gourmet/recindex.py:433: Parameter (args) not used
gourmet/recindex.py:460: No class attribute (recipe_table) found
gourmet/recindex.py:462: Parameter (args) not used
gourmet/recindex.py:478: Parameter (args) not used
gourmet/recindex.py:503: (iter) shadows builtin
gourmet/recindex.py:510: Parameter (args) not used
gourmet/recindex.py:510: Parameter (colnum) not used
gourmet/recindex.py:510: Parameter (renderer) not used
gourmet/recindex.py:524: (iter) shadows builtin
gourmet/recindex.py:537: Parameter (args) not used
gourmet/recindex.py:537: Parameter (colnum) not used
gourmet/recindex.py:537: Parameter (renderer) not used
gourmet/recindex.py:543: Parameter (widget) not used
gourmet/recindex.py:575: Passing a constant string to getattr, consider direct reference
gourmet/recindex.py:580: Parameter (args) not used
gourmet/recindex.py:580: Parameter (column_number) not used
gourmet/recindex.py:580: Parameter (model) not used
gourmet/recindex.py:612: Parameter (args) not used
gourmet/recindex.py:617: Local variable (selected) not used
gourmet/recindex.py:629: No class attribute (visible) found
gourmet/recindex.py:684: Function return types are inconsistent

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

gourmet/shopgui.py:3: Imported module (string) not used
gourmet/shopgui.py:3: Imported module (sys) not used
gourmet/shopgui.py:3: Module (os) re-imported
gourmet/shopgui.py:4: Imported module (reccard) not used
gourmet/shopgui.py:102: No class attribute (rg) found
gourmet/shopgui.py:132: No class attribute (change_category) found
gourmet/shopgui.py:153: Parameter (args) not used
gourmet/shopgui.py:166: Parameter (widget) not used
gourmet/shopgui.py:168: No class attribute (sh) found
gourmet/shopgui.py:178: No class attribute (get_catmodel) found
gourmet/shopgui.py:296: (iter) shadows builtin
gourmet/shopgui.py:332: Parameter (context) not used
gourmet/shopgui.py:341: Parameter (context) not used
gourmet/shopgui.py:341: Parameter (info) not used
gourmet/shopgui.py:341: Parameter (time) not used
gourmet/shopgui.py:341: Parameter (tv) not used
gourmet/shopgui.py:344: Parameter (context) not used
gourmet/shopgui.py:344: Parameter (info) not used
gourmet/shopgui.py:344: Parameter (time) not used
gourmet/shopgui.py:352: (iter) shadows builtin
gourmet/shopgui.py:354: (iter) shadows builtin
gourmet/shopgui.py:360: No class attribute (commit_category_orders) found
gourmet/shopgui.py:363: No class attribute (sh) found
gourmet/shopgui.py:365: No class attribute (sh) found
gourmet/shopgui.py:366: No class attribute (sh) found
gourmet/shopgui.py:367: No class attribute (sh) found
gourmet/shopgui.py:368: No class attribute (sh) found
gourmet/shopgui.py:370: No class attribute (sh) found
gourmet/shopgui.py:384: Parameter (context) not used
gourmet/shopgui.py:384: Parameter (time) not used
gourmet/shopgui.py:387: No class attribute (dragged) found
gourmet/shopgui.py:395: (iter) shadows builtin
gourmet/shopgui.py:398: No class attribute (sh) found
gourmet/shopgui.py:400: Local variable (e) not used
gourmet/shopgui.py:401: No class attribute (message) found
gourmet/shopgui.py:414: No class attribute (lst) found
gourmet/shopgui.py:414: No class attribute (organize_list) found
gourmet/shopgui.py:425: Parameter (args) not used
gourmet/shopgui.py:433: No class attribute (sh) found
gourmet/shopgui.py:437: Parameter (args) not used
gourmet/shopgui.py:444: No class attribute (sh) found
gourmet/shopgui.py:450: No class attribute (sh) found
gourmet/shopgui.py:453: No class attribute (sh) found
gourmet/shopgui.py:464: No class attribute (get_catmodel) found
gourmet/shopgui.py:468: Parameter (args) not used
gourmet/shopgui.py:468: Parameter (menuitem) not used
gourmet/shopgui.py:475: No class attribute (widget) found
gourmet/shopgui.py:478: No class attribute (sh) found
gourmet/shopgui.py:481: No class attribute (setup_popup) found
gourmet/shopgui.py:489: Parameter (args) not used
gourmet/shopgui.py:494: Passing a constant string to getattr, consider direct reference
gourmet/shopgui.py:496: Passing a constant string to getattr, consider direct reference
gourmet/shopgui.py:501: Parameter (args) not used
gourmet/shopgui.py:506: Passing a constant string to getattr, consider direct reference
gourmet/shopgui.py:508: Passing a constant string to getattr, consider direct reference
gourmet/shopgui.py:519: Parameter (model) not used
gourmet/shopgui.py:519: Parameter (path) not used
gourmet/shopgui.py:547: Local variable (get_application) not used
gourmet/shopgui.py:677: Parameter (args) not used
gourmet/shopgui.py:714: Comparisons with True are not necessary and may not work as expected
gourmet/shopgui.py:768: (iter) shadows builtin
gourmet/shopgui.py:774: Parameter (vc) not used
gourmet/shopgui.py:796: Parameter (space_after) not used
gourmet/shopgui.py:796: Parameter (space_before) not used
gourmet/shopgui.py:801: (iter) shadows builtin
gourmet/shopgui.py:813: (iter) shadows builtin
gourmet/shopgui.py:821: Parameter (args) not used
gourmet/shopgui.py:825: Parameter (args) not used
gourmet/shopgui.py:828: Parameter (args) not used
gourmet/shopgui.py:844: Parameter (args) not used
gourmet/shopgui.py:854: Parameter (args) not used
gourmet/shopgui.py:876: Parameter (args) not used
gourmet/shopgui.py:887: Parameter (args) not used
gourmet/shopgui.py:924: (iter) shadows builtin
gourmet/shopgui.py:959: Parameter (args) not used
gourmet/shopgui.py:961: Local variable (crt) not used
gourmet/shopgui.py:962: (iter) shadows builtin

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
saxon@smithwicks:~/projects/gourmet-dev$ 
saxon@smithwicks:~/projects/gourmet-dev$ 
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
gourmet/GourmetRecipeManager.py:41: unused import 'rtf_exporter' (90% confidence)
gourmet/GourmetRecipeManager.py:42: unused variable 'rtf' (60% confidence)
gourmet/GourmetRecipeManager.py:45: unused variable 'rtf' (60% confidence)
gourmet/GourmetRecipeManager.py:105: unused variable 'prefname' (60% confidence)
gourmet/GourmetRecipeManager.py:107: unused attribute 'USE_FRACTIONS' (60% confidence)
gourmet/GourmetRecipeManager.py:109: unused attribute 'USE_FRACTIONS' (60% confidence)
gourmet/GourmetRecipeManager.py:120: unused function 'update_splash' (60% confidence)
gourmet/GourmetRecipeManager.py:129: unused function 'show_progress_dialog' (60% confidence)
gourmet/GourmetRecipeManager.py:144: unused attribute 'prog' (60% confidence)
gourmet/GourmetRecipeManager.py:187: unused attribute 'inginfo' (60% confidence)
gourmet/GourmetRecipeManager.py:202: unused function 'update_reccards' (60% confidence)
gourmet/GourmetRecipeManager.py:208: unused function 'go_menu' (60% confidence)
gourmet/GourmetRecipeManager.py:234: unused attribute 'merged_go_menus' (60% confidence)
gourmet/GourmetRecipeManager.py:632: unused function 'set_accel_paths' (60% confidence)
gourmet/GourmetRecipeManager.py:657: unused variable 'user_data' (60% confidence)
gourmet/GourmetRecipeManager.py:673: unused variable 'mask' (60% confidence)
gourmet/GourmetRecipeManager.py:941: unused attribute 'act_on_row_widgets' (60% confidence)
gourmet/GourmetRecipeManager.py:955: unused variable 'prefname' (60% confidence)
gourmet/GourmetRecipeManager.py:970: unused attribute 'hidden' (60% confidence)
gourmet/GourmetRecipeManager.py:1378: unused function 'reset_prog_thr' (60% confidence)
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
gourmet/reccard.py:17: unused import 'timeEntry' (90% confidence)
gourmet/reccard.py:666: unused variable 'lbl' (60% confidence)
gourmet/reccard.py:762: unused function 'create_ing_alist' (60% confidence)
gourmet/reccard.py:851: unused attribute 'page_specific_handlers' (60% confidence)
gourmet/reccard.py:1390: unused attribute 'db_prop' (60% confidence)
gourmet/reccard.py:1403: unused attribute 'db_prop' (60% confidence)
gourmet/reccard.py:1626: unused attribute 'images' (60% confidence)
gourmet/reccard.py:1655: unused attribute 'db_prop' (60% confidence)
gourmet/reccard.py:1700: unused variable 'ING_COL' (60% confidence)
gourmet/reccard.py:1701: unused variable 'AMT_COL' (60% confidence)
gourmet/reccard.py:1702: unused variable 'UNIT_COL' (60% confidence)
gourmet/reccard.py:1704: unused variable 'OPTIONAL_COL' (60% confidence)
gourmet/reccard.py:1761: unused variable 'undoable' (60% confidence)
gourmet/reccard.py:1805: unused variable 'shop_cat' (60% confidence)
gourmet/reccard.py:1807: unused variable 'undoable' (60% confidence)
gourmet/reccard.py:1820: unused variable 'shop_cat' (60% confidence)
gourmet/reccard.py:2279: unused function 'my_isearch' (60% confidence)
gourmet/reccard.py:2340: unused variable 'cellrenderer' (60% confidence)
gourmet/reccard.py:2506: unused variable 'info' (60% confidence)
gourmet/reccard.py:2881: unused attribute 'manually' (60% confidence)
gourmet/reccard.py:2911: unused function 'change_key' (60% confidence)
gourmet/reccard.py:2932: unused function 'disconnect_manually' (60% confidence)
gourmet/reccard.py:2933: unused attribute 'manually' (60% confidence)
gourmet/reccard.py:2936: unused function 'reconnect_manually' (60% confidence)
gourmet/reccard.py:2937: unused attribute 'manually' (60% confidence)
gourmet/reccard.py:3087: unused attribute '_in_update_from_yield' (60% confidence)
gourmet/reccard.py:3092: unused attribute '_in_update_from_yield' (60% confidence)
gourmet/reccard.py:3119: unused import 'pdb' (90% confidence)
gourmet/reccard.py:3129: unsatisfiable 'if' condition (100% confidence)
gourmet/recindex.py:73: unused attribute 'SEARCH_MENU_KEY' (60% confidence)
gourmet/recindex.py:78: unused attribute 'srchLimitClearButton' (60% confidence)
gourmet/recindex.py:571: unused variable 'column_number' (60% confidence)
gourmet/recindex.py:625: unused function 'visibility_fun' (60% confidence)
gourmet/recindex.py:664: unused attribute 'made_categories' (60% confidence)
gourmet/recindex.py:666: unused function '_get_slice_' (60% confidence)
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
gourmet/shopgui.py:341: unused variable 'info' (60% confidence)
gourmet/shopgui.py:342: unused attribute 'drag_selection' (60% confidence)
gourmet/shopgui.py:344: unused variable 'info' (60% confidence)
gourmet/shopgui.py:468: unused function 'add_sel_to_newcat' (60% confidence)
gourmet/shopgui.py:468: unused variable 'menuitem' (60% confidence)
gourmet/shopgui.py:774: unused variable 'vc' (60% confidence)
gourmet/shopgui.py:796: unused variable 'space_after' (60% confidence)
gourmet/shopgui.py:796: unused variable 'space_before' (60% confidence)
gourmet/shopgui.py:961: unused variable 'crt' (60% confidence)
gourmet/shopgui.py:983: unused class 'TestIngredientAndPantryList' (60% confidence)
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
saxon@smithwicks:~/projects/gourmet-dev$ 
saxon@smithwicks:~/projects/gourmet-dev$ 
saxon@smithwicks:~/projects/gourmet-dev$ pyflakes gourmet/*.py
gourmet/check_encodings.py:163: local variable 'offset' is assigned to but never used
gourmet/convert.py:881: local variable 'flag' is assigned to but never used
gourmet/convert.py:898: local variable 'format_string' is assigned to but never used
gourmet/gdebug.py:62: local variable 'line' is assigned to but never used
gourmet/GourmetRecipeManager.py:18: 'exporters' imported but unused
gourmet/GourmetRecipeManager.py:27: 'gglobals.launch_url' imported but unused
gourmet/GourmetRecipeManager.py:41: 'exporters.rtf_exporter' imported but unused
gourmet/GourmetRecipeManager.py:474: undefined name 'use_threads'
gourmet/GourmetRecipeManager.py:704: local variable 'r' is assigned to but never used
gourmet/GourmetRecipeManager.py:1311: undefined name 'gt'
gourmet/GourmetRecipeManager.py:1314: undefined name 'gt'
gourmet/GourmetRecipeManager.py:1382: undefined name 'gt'
gourmet/GourmetRecipeManager.py:1384: undefined name 'gt'
gourmet/GourmetRecipeManager.py:1388: undefined name 'gt'
gourmet/GourmetRecipeManager.py:1391: undefined name 'gt'
gourmet/GourmetRecipeManager.py:1410: 'profile' imported but unused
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
gourmet/reccard.py:17: 'gtk_extras.ratingWidget' imported but unused
gourmet/reccard.py:17: 'gtk_extras.timeEntry' imported but unused
gourmet/reccard.py:410: 'shopgui' imported but unused
gourmet/reccard.py:574: local variable 'opt' is assigned to but never used
gourmet/reccard.py:657: undefined name 'gt'
gourmet/reccard.py:675: undefined name 'gt'
gourmet/reccard.py:1318: local variable 'text' is assigned to but never used
gourmet/reccard.py:2310: local variable 'd' is assigned to but never used
gourmet/reccard.py:2623: local variable 'density' is assigned to but never used
gourmet/reccard.py:2736: local variable 'gi' is assigned to but never used
gourmet/reccard.py:3031: local variable 'iter' is assigned to but never used
gourmet/reccard.py:3119: 'pdb' imported but unused
gourmet/recindex.py:618: local variable 'selected' is assigned to but never used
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
gourmet/shopgui.py:3: 'string' imported but unused
gourmet/shopgui.py:3: 'sys' imported but unused
gourmet/shopgui.py:3: 'pango' imported but unused
gourmet/shopgui.py:4: 'reccard' imported but unused
gourmet/shopgui.py:5: 'gtk_extras.mnemonic_manager' imported but unused
gourmet/shopgui.py:400: local variable 'e' is assigned to but never used
gourmet/shopgui.py:547: 'GourmetRecipeManager.get_application' imported but unused
gourmet/shopgui.py:961: local variable 'crt' is assigned to but never used
gourmet/shopping.py:327: undefined name 'de'
gourmet/threadManager.py:129: local variable 'paused_emitted' is assigned to but never used
gourmet/threadManager.py:394: redefinition of unused 'gtk' from line 30
gourmet/timeScanner.py:7: 'xml.sax.saxutils' imported but unused
gourmet/timeScanner.py:68: redefinition of unused 'gtk' from line 4
gourmet/Undo.py:559: redefinition of unused 'gtk' from line 1
saxon@smithwicks:~/projects/gourmet-dev$ 
```
