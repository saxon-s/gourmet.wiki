
[Filesystem structure of a Python project](http://as.ynchrono.us/2007/12/filesystem-structure-of-python-project_21.html)

```
gourmet
├── bin
├── build
│   ├── bdist.linux-x86_64
│   ├── lib.linux-x86_64-2.7
│   │   └── gourmet
│   │       ├── backends
│   │       ├── defaults
│   │       ├── exporters
│   │       ├── gtk_extras
│   │       ├── importers
│   │       ├── plugins
│   │       │   ├── browse_recipes
│   │       │   │   └── images
│   │       │   ├── check_for_unicode_16
│   │       │   ├── duplicate_finder
│   │       │   ├── email_plugin
│   │       │   ├── field_editor
│   │       │   ├── import_export
│   │       │   │   ├── archive_plugin
│   │       │   │   ├── epub_plugin
│   │       │   │   ├── gxml_plugin
│   │       │   │   ├── html_plugin
│   │       │   │   ├── krecipe_plugin
│   │       │   │   ├── mastercook_import_plugin
│   │       │   │   ├── mealmaster_plugin
│   │       │   │   ├── mycookbook_plugin
│   │       │   │   ├── pdf_plugin
│   │       │   │   ├── plaintext_plugin
│   │       │   │   ├── web_import_plugin
│   │       │   │   └── website_import_plugins
│   │       │   ├── key_editor
│   │       │   ├── listsaver
│   │       │   ├── nutritional_information
│   │       │   │   └── images
│   │       │   ├── python_shell
│   │       │   ├── shopping_associations
│   │       │   ├── spellcheck
│   │       │   ├── unit_converter
│   │       │   ├── unit_display_prefs
│   │       │   └── web_plugin
│   │       │       └── gourmetweb
│   │       │           └── recview
│   │       └── util
│   ├── mo
│   │   ├── af
│   │   │   └── LC_MESSAGES
│   │   ├── ar
│   │   │   └── LC_MESSAGES
│   │   ├── az
│   │   │   └── LC_MESSAGES
│   │   ├── bg
│   │   │   └── LC_MESSAGES
│   │   ├── bs
│   │   │   └── LC_MESSAGES
│   │   ├── ca
│   │   │   └── LC_MESSAGES
│   │   ├── cs
│   │   │   └── LC_MESSAGES
│   │   ├── da
│   │   │   └── LC_MESSAGES
│   │   ├── de
│   │   │   └── LC_MESSAGES
│   │   ├── de_AT
│   │   │   └── LC_MESSAGES
│   │   ├── el
│   │   │   └── LC_MESSAGES
│   │   ├── en_AU
│   │   │   └── LC_MESSAGES
│   │   ├── en_CA
│   │   │   └── LC_MESSAGES
│   │   ├── en_GB
│   │   │   └── LC_MESSAGES
│   │   ├── eo
│   │   │   └── LC_MESSAGES
│   │   ├── es
│   │   │   └── LC_MESSAGES
│   │   ├── et
│   │   │   └── LC_MESSAGES
│   │   ├── fa
│   │   │   └── LC_MESSAGES
│   │   ├── fi
│   │   │   └── LC_MESSAGES
│   │   ├── fr
│   │   │   └── LC_MESSAGES
│   │   ├── ga
│   │   │   └── LC_MESSAGES
│   │   ├── gl
│   │   │   └── LC_MESSAGES
│   │   ├── he
│   │   │   └── LC_MESSAGES
│   │   ├── hi
│   │   │   └── LC_MESSAGES
│   │   ├── hr
│   │   │   └── LC_MESSAGES
│   │   ├── hu
│   │   │   └── LC_MESSAGES
│   │   ├── id
│   │   │   └── LC_MESSAGES
│   │   ├── is
│   │   │   └── LC_MESSAGES
│   │   ├── it
│   │   │   └── LC_MESSAGES
│   │   ├── ja
│   │   │   └── LC_MESSAGES
│   │   ├── lt
│   │   │   └── LC_MESSAGES
│   │   ├── lv
│   │   │   └── LC_MESSAGES
│   │   ├── mk
│   │   │   └── LC_MESSAGES
│   │   ├── ms
│   │   │   └── LC_MESSAGES
│   │   ├── nb
│   │   │   └── LC_MESSAGES
│   │   ├── nl
│   │   │   └── LC_MESSAGES
│   │   ├── nl_BE
│   │   │   └── LC_MESSAGES
│   │   ├── oc
│   │   │   └── LC_MESSAGES
│   │   ├── pl
│   │   │   └── LC_MESSAGES
│   │   ├── pt
│   │   │   └── LC_MESSAGES
│   │   ├── pt_BR
│   │   │   └── LC_MESSAGES
│   │   ├── ro
│   │   │   └── LC_MESSAGES
│   │   ├── ru
│   │   │   └── LC_MESSAGES
│   │   ├── sk
│   │   │   └── LC_MESSAGES
│   │   ├── sl
│   │   │   └── LC_MESSAGES
│   │   ├── sr
│   │   │   └── LC_MESSAGES
│   │   ├── sv
│   │   │   └── LC_MESSAGES
│   │   ├── th
│   │   │   └── LC_MESSAGES
│   │   ├── tr
│   │   │   └── LC_MESSAGES
│   │   ├── uk
│   │   │   └── LC_MESSAGES
│   │   ├── yi
│   │   │   └── LC_MESSAGES
│   │   ├── zh
│   │   │   └── LC_MESSAGES
│   │   ├── zh_CN
│   │   │   └── LC_MESSAGES
│   │   ├── zh_HK
│   │   │   └── LC_MESSAGES
│   │   └── zh_TW
│   │       └── LC_MESSAGES
│   ├── scripts-2.7
│   └── share
│       ├── appdata
│       ├── applications
│       └── gourmet
│           └── plugins
│               └── import_export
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

221 directories
```