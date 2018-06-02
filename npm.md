Update npm itself
```bash
sudo npm install npm -g
```

Locally and globally

Operation|Locally|Globally
---|---|---
Print packages|npm ls|npm ls -g
Install a package|npm install \<package>|npm install \<package> -g
Uninstall a package|npm uninstall \<package>|npm uninstall \<package> -g
Uninstall a package removing it from `dependencies`|npm uninstall \<package> --save
Uninstall a package removing it from `devDependencies`|npm uninstall \<package> --save-dev

Install a local package adding it to the `dependencies` object of `package.json`
```bash
npm install <package> --save
```

Install a local package adding it to the `devDependencies` object of `package.json`
```bash
npm install <package> --save-dev
```