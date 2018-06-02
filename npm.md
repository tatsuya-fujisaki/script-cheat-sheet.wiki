Update npm itself
```bash
sudo npm install npm -g
```

Locally and globally

Operation|Locally|Globally
---|---|---
Print packages|npm ls|npm ls -g
Create `package.json`|npm init -y|(n/a)
Install a package|npm install \<package> --no-save|sudo npm install \<package> -g
Uninstall a package|npm uninstall \<package>|sudo npm uninstall \<package> -g
Run a local package|npx \<package>|(n/a)
Install local packages in all types of dependencies in `package.json`|npm install|(n/a)
Install local packages in all types of dependencies except `devDependencies` in `package.json`|npm install --production|(n/a)
Install a local package adding it to `dependencies` in `package.json`|npm install <package>|(n/a)
Install a local package adding it to `devDependencies` in `package.json`|npm install <package> -D|(n/a)
Uninstall a local package removing it from `dependencies` in `package.json`|npm uninstall \<package>|(n/a)
Uninstall a local package removing it from `devDependencies` in `package.json`|npm uninstall \<package> -D|(n/a)