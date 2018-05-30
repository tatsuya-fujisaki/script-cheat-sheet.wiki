# How to upgrade pip
This operation requires administrative rights
```batch
pip install --upgrade pip
```

# How to install a package
`--user` is to install a package deep under `%USERPROFILE%` so does not require administrative rights
```batch
pip install --user --upgrade <package>
```

# How to uninstall a package
```batch
pip uninstall -y <package>
```

# How to list installed packages
```batch
pip list
```

# How to list the installed location of a package
```batch
pip show <package>
```