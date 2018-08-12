# How to upgrade pip
Run command prompt as administrator in Windows instead of prepending `sudo`
```bash
sudo python -m pip install --upgrade pip
```

# How to install a package
`--user` is to install a package deep under `%USERPROFILE%` so does not require administrative rights
```bash
pip install --user --upgrade <package>
```

# How to uninstall a package
```bash
pip uninstall -y <package>
```

# How to list installed packages
```batch
pip list
```

# How to list the installed location of a package
```bash
pip show <package>
```