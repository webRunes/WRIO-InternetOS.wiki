Launch
```
npm install
```
to download all dependencies in ./node_modules:
* npm packets
* packets of webRunes/Login-WRIO-App, webRunes/Pinger-WRIO-App, webRunes/Plus-WRIO-App (for this, packages.json in the repositories must be configured)
_To use the current version in dependencies, package versions must be kept updated_

Launch
```
npm start
```
to run bundle: WRIO.js
It is enough to connect only WRIO.js to the html page.
At assembly the following transformations are used:
* envify --NODE_ENV production
* reactify
* uglifyify

After assembling the bundle, the removal of unnecessary modules starts.
```
gulp clear
```

## Versions
_To use the current version in dependencies, package versions must be kept updated_

Updating the package version occurs when all conditions are met:
* The code "npm start" equal to 0
* The author of the last commit is "Alexey Anshakov" (merge is update the version, but not a Pull Request)

Updating is done by the command:
```npm version patch```[doc](https://docs.npmjs.com/cli/version)
