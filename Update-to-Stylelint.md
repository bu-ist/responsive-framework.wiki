1. Run `npm install stylelint`
1. Run `npm install stylelint-config-wordpress`
1. Run `npm uninstall grunt-sass-lint`
1. Add the following files: .stylelintrc.json
1. Remove the following files: .sasslintrc
1. In codeclimate.yml, under prepare: fetch, change the first url and path parameters to the following: ```- url: "https://raw.githubusercontent.com/bu-ist/coding-standards/master/code-climate-rule-sets/.stylelintrc.json"
      path: ".stylelintrc.json"```
1. Add ```stylelint:
    enabled: true
    config:
      file_extensions: scss``` to engines
1. Remove ```sass-lint:
    enabled: true``` from engines
1. Remove the `sasslint` task and all `sasslint` calls from `Gruntfile.js`
1. In package.json, add the following two scripts: 

```
"styles:lint": "stylelint \"**/*.scss\" --cache || echo \"\"",
    "styles:fix": "stylelint \"**/*.scss\" --cache --fix --s || echo \"\" && npm run styles:fix:success --s && npm run styles:fix:warn --s",
      "styles:fix:success": "echo \"\\033[32mSuccess! Fixed style errors where possible.\\x1b[0m\"",
      "styles:fix:warn": "echo \"\\033[33m\nErrors which could not be resolved automatically are listed above. Please review changes carefully in Tower or your git management tool of choice before committing, as errors can occur, especially in Sass maps.\n\\x1b[0m\""
```

Finally, test by doing the following:

Run `npm install`
Run `npm run styles:lint`