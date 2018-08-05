# Rough todo list and log of work in progress ...

## Links
* [PyGObject Read The Docs](https://pygobject.readthedocs.io/en/latest/)
* [PyGObject Gitlab Project](https://gitlab.gnome.org/GNOME/pygobject/tree/master)
* [PyGObject Introspection Porting](https://wiki.gnome.org/Projects/PyGObject/IntrospectionPorting)
* [PyGTKCompat](https://wiki.gnome.org/Projects/PyGObject/PyGTKCompat)
* [The Python for GTK+ 3 tutorial](https://python-gtk-3-tutorial.readthedocs.io/en/latest/introduction.html)
* [Python GTK+ 3 Symbol Mapping](https://lazka.github.io/pgi-docs/#Gtk-3.0)
* [Migrating from GTK+ 2.x to GTK+ 3 Guide](https://developer.gnome.org/gtk3/stable/gtk-migrating-2-to-3.html)

## Step 0: Create development environment
1. Create development branch `pygobject`
1. Tools used:
* `pychecker`
* `vulture`
* `pyflakes`
* `autoflake`
* `isort`
* `pep8radius`
* `pygi-convert.sh`

## Step 1: Clean-up Code
1. Add a newline between the hashbang line `#!/usr/bin/env python` and the `import` statements to aid conversion scrips:
* `grep -rl '\#!\/usr\/bin\/env python' gourmet | xargs sed -i 's/\#!\/usr\/bin\/env python/\#!\/usr\/bin\/env python\n/g'`
* Files Modified:
```
gourmet/prefs.py
gourmet/exporters/recipe_emailer.py
gourmet/plugins/web_plugin/manage.py
gourmet/shopgui.py
gourmet/gtk_extras/WidgetSaver.py
gourmet/gtk_extras/optionTable.py
gourmet/gtk_extras/dialog_extras.py
gourmet/test/test_gourmet.py
gourmet/GourmetRecipeManager.py
gourmet/recindex.py
gourmet/OptionParser.py
gourmet/reccard.py
```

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


## Step 2: PyGTKCompat
The pygtkcompat module provides a PyGTK compatible API on top of gobject-introspection which makes it possible to run the application on top of both PyGTK and gobject-introspection at the same time.

1. Port the application to using latest PyGTK API (version [2.24.2](https://pypi.org/project/PyGTK/)) for instance:

`widget.window` becomes `widget.get_window()`

and so on.

1. Once the application has been updated to the latest PyGTK API, you can then import pygtkcompat and enable the parts you need. For instance, to enable PyGTK compatible API on top of the Gtk 3.0 typelib and compatible with both PyGTK and [PyGI](http://mindbending.org/en/pygi-the-new-pygtk), use the following:

```
try:
    from gi import pygtkcompat
except ImportError:
    pygtkcompat = None

if pygtkcompat is not None:
    pygtkcompat.enable() 
    pygtkcompat.enable_gtk(version='3.0')

import gtk
```
That's it, if you're lucky enough and you're not using any strange/weird apis you should be able to run your application.

## Migrating PyGTK2 Code
https://wiki.ubuntu.com/MeetingLogs/appdevweek1104/GObjectIntrospection

https://wiki.ubuntu.com/MeetingLogs/appdevweek1104/PyGI

The PyGTK vs. PyGI code for a "Hello" message box, are actually very similar in structure:
* PyGTK:
`$ python -c 'import gtk; gtk.MessageDialog(None, 0, gtk.MESSAGE_INFO, gtk.BUTTONS_CLOSE, "Hello World").run()'`
* PyGI:
`$ python -c 'from gi.repository import Gtk; Gtk.MessageDialog(None, 0, Gtk.MessageType.INFO, Gtk.ButtonsType.CLOSE, "Hello World").run()'`

## Step 2: The Great Renaming
The biggest part in terms of volume of code changed is basically just a renaming exercise, e.g. `gtk.*` now becomes `Gtk.*`, and `gtk.MESSAGE_INFO` becomes `Gtk.MessageType.INFO`.

Likewise, the imports need to be updated: `import gtk` becomes `from gi.repository import Gtk`.

Fortunately this is is a mechanical task which can be automated. The pygobject git tree has a script `pygi-conver.sh` which is a long list of `perl -pe 's/old/new/'` string replacements. The script is available from from http://git.gnome.org/browse/pygobject/tree/pygi-convert.sh.

The script is brute force, but surprisingly effective, and for small applications chances are that it will already produce something which actually runs.

Note that this script is in no way finished, and should be considered a collaborative effort amongst porters. So if you have something which should be added there, please don't hesitate to open a bug or ping me or someone else on IRC (see below). We pygobject devs will be happy to improve the script.

When you just run pygi-convert.sh in your project tree, it will work on all *.py files.

If you have other Python code there which is named differently (such as bin/myprogram), you should run it once more with all these file names as argument.

Before PyGObject 3, bindings where not generated automatically through gobject introspection and where provided
as separate Python libraries like pygobject, pygtk, pygst etc. They are called static bindings.
1. Run the PyGi convert script to covert naming differences between pygtk static and pygobject dynamic bindings. Execute `./pygi-convert.sh *` from gourmet root directory.
1. Check/Verify the changes made (e.g. using `git diff`)
1. Remove or replace any remaining static bindings, i.e. `import gtk`, `import gdk`, `import glib`, `import gobject` (`git grep -w gtk`)
1. Clean up imports (isort)
1. Check/Verify the changes made (e.g. using `git diff`)
1. Try to run Gourmet
1. Review and fix errors

## Step 3: Wash, Rinse, Repeat

1. Continue porting by hand


## Install Dependencies
* `sudo apt install python-gi python-gi-cairo python3-gi python3-gi-cairo gir1.2-gtk-3.0`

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
1. `gtk.Tooltips` --> `Gtk.Tooltip`
1. `gtk.ComboBox.get_active_text` --> `Gtk.ComboBoxText.get_active_text`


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
# Pango Test Scale Constants
[Missing Pango text scale constants in PyGObject 3.0 (Ubuntu 11.10)](http://consciouslyusing.blogspot.com/2012/01/heads-up-missing-pango-text-scale.html)
[Pango text scale constants](https://developer.gnome.org/pango/stable/pango-Text-Attributes.html#PANGO-SCALE-XX-SMALL:CAPS)

```
import gi
gi.require_version('Gtk', '3.0')
from gi.repository import Gtk
```

The following section is copied from [Porting from Static Bindings](http://pygobject.readthedocs.io/en/latest/guide/porting.html)
# Porting Tips for GTK+
While PyGObject theoretically supports GTK+ 2.0 it is not really usable. It will be easier to port to GTK+ 3.0 right away.

For some general advice regarding the migration from GTK+ 2.0 to 3.0 see the offical migration guide. If you need to know how a C symbol is exposed in Python have a look at the symbol mapping listing.

Using the pygtkcompat Compatibility Layer
PyGObject ships a compatibility layer for pygtk which partially emulates the old interfaces:
```
from gi import pygtkcompat
pygtkcompat.enable()
pygtkcompat.enable_gtk(version='3.0')

import gtk
```
enable() has to be called once before the first gtk import.

Note that pygtkcompat is just for helping you through the transition by allowing you to port one module at a time. Only a limited subset of the interfaces are emulated correctly and you should try to get rid of it in the end.

## Default Encoding Changes
Importing gtk had the side effect of changing the default Python encoding from ASCII to UTF-8 (check sys.
getdefaultencoding()) and that no longer happens with PyGObject. Since text with pygtk is returned as utf-8
encoded str, your code is likely depending auto-decoding in many places and you can change it manually by doing:

```
# Python 2 only
import sys
reload(sys)
sys.setdefaultencoding("utf-8")
# see if auto decoding works:
assert '\xc3\xb6' + u'' == u'\xf6'
```

While this is not officially supported by Python I don’t know of any downsides. Once you are sure that you explicitly decode in all places or you move to Python 3 where things are unicode by default you can remove this again.
