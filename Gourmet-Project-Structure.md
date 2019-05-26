The Gourmet directory layout is structured to comply more to http://as.ynchrono.us/2007/12/filesystem-structure-of-python-project_21.html
[Filesystem structure of a Python project](http://as.ynchrono.us/2007/12/filesystem-structure-of-python-project_21.html)

```
gourmet
├── bin
├── build
│   ├── bdist.linux-x86_64
│   └── lib.linux-x86_64-2.7
│
├── data
│   ├── icons
│   │   ├── 48x48
│   │   │   └── apps
│   │   └── scalable
│   │       └── apps
│   ├── images
│   ├── sound
│   └── style
├── dist
├── gourmet
│   ├── backends
│   ├── defaults
│   ├── exporters
│   │   └── reference_setup
│   ├── gtk_extras
│   ├── importers
│   ├── plugins
│   │   ├── browse_recipes
│   │   │   └── images
│   │   ├── check_for_unicode_16
│   │   ├── duplicate_finder
│   │   ├── email_plugin
│   │   ├── field_editor
│   │   ├── import_export
│   │   │   ├── archive_plugin
│   │   │   ├── epub_plugin
│   │   │   ├── gxml_plugin
│   │   │   ├── html_plugin
│   │   │   ├── krecipe_plugin
│   │   │   ├── mastercook_import_plugin
│   │   │   ├── mealmaster_plugin
│   │   │   ├── mycookbook_plugin
│   │   │   ├── pdf_plugin
│   │   │   ├── plaintext_plugin
│   │   │   ├── web_import_plugin
│   │   │   └── website_import_plugins
│   │   ├── key_editor
│   │   ├── listsaver
│   │   ├── nutritional_information
│   │   │   └── images
│   │   ├── python_shell
│   │   ├── shopping_associations
│   │   ├── spellcheck
│   │   ├── unit_converter
│   │   ├── unit_display_prefs
│   │   └── web_plugin
│   │       └── gourmetweb
│   │           ├── recview
│   │           └── templates
│   ├── test
│   │   ├── old_databases
│   │   │   ├── gourmet-0.11.2
│   │   │   └── gourmet-0.13.8
│   │   ├── recipe_files
│   │   └── reference_setup
│   └── util
├── po
└── ui
    └── catalog
```