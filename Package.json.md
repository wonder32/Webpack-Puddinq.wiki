The package json has a the dependencies you will need to install (npm install) all functionality.

in here are all commands you can run while in the root folder of the theme:

```
    "dev": "webpack --watch",
    "build": "webpack --mode=production",
    "clean": "rm -rf ./assets/dist/css/* ./assets/dist/js/*",
    "eslint": "eslint \"assets/src/js/**/*.{js,jsx}\" --quiet",
    "eslint:fix": "eslint \"assets/src/js/**/*.{js,jsx}\" --quiet --fix",
    "stylelint": "stylelint \"assets/src/scss/**/*.{css,scss}\"",
    "stylelint:fix": "stylelint \"assets/src/scss/**/*.{css,scss}\" --fix"
```

run them like:

```
$ npm run dev
```