# Porting in progress ...

## Step 1: Clean up imports
1. Create dev branch `pygobject`
1. Ensure there is a newline after the shebang line `#!/usr/bin/env python`
1. Split multiple imports on one line to multiple line imports (`autoflake`)
1. Remove unused imports (`autoflake`)
1. Clean up imports (`isort`)
1. Check/Verify the changes made (e.g. using `git diff`)
1. run Gourmet and perform a sanity test
1. commit changes

## Step 2: Run pygi-convert Script
1. run PyGi Convert script from gourmet root directory`./pygi-convert.sh *`
1. Check/Verify the changes made (e.g. using `git diff`)
1. remove any `gtk`,`gdk`, etc static bindings
1. Clean up imports (isort)
1. Check/Verify the changes made (e.g. using `git diff`)
1. attempt to run Gourmet
1. Continue porting by hand

## Step 3: Update GTK Library Constants
There are a bunch of changes in the structure of the library. Most constants like `gtk.CONSTANT_NAME` have changed to something like `Gtk.SubLibrary.NAME`. For instance, `gtk.gdk.LEAVE_NOTIFY_MASK` is now `Gdk.EventMask.LEAVE_NOTIFY_MASK`; `gtk.STATE_NORMAL` is `Gtk.StateFlags.NORMAL`; and `gtk.EXPAND` is `Gtk.AttachOptions.EXPAND`.

## Step 4: Update APIs
But last thing is that the library has a bunch of changes in the API. Classes, methods, properties, arguments and return values have all changed. So expect the unexpected!

## Step 5: Replace Deprecated Modules

