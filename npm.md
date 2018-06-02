Update npm itself
```bash
sudo npm install npm -g
```

Locally and globally

Operation|Locally|Globally
---|---|---
Print packages|npm ls|npm ls -g
Install packages in `package.json`|npm install|(n/a)
Install a package|npm install \<package>|npm install \<package> -g
Install a local package adding it to `dependencies` in `package.json`|npm install <package> -P|(n/a)
Install a local package adding it to `devDependencies` in `package.json`|npm install <package> -D|(n/a)
Uninstall a package|npm uninstall \<package>|npm uninstall \<package> -g
Uninstall a package removing it from `dependencies` in `package.json`|npm uninstall \<package> -P|(n/a)
Uninstall a package removing it from `devDependencies` in `package.json`|npm uninstall \<package> -D|(n/a)
Run a local pacakge|npx \<package>|(n/a)