Install Gourmet using setup.py:
```$ python setup.py install --record grm-installed-files.txt```

Uninstall Gourmet on Linux:
```$ xargs rm -rf < files.txt```

Uninstall Gourmet on Windows using Powershell:
```> Get-Content files.txt | ForEach-Object {Remove-Item $_ -Recurse -Force}```
