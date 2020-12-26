## ESLint Setting

[ESLint Official Docs](https://eslint.org/docs/user-guide/configuring)

### Install ESLint
```
yarn add -D eslint
```
### Configure ESLint
Two primary ways to configure ESLint

1. Use eslintConfig field in a package.json file
```json=
//.package.json
{
    ...,
    "eslintConfig": {
    "extends": [
      "react-app",
      "react-app/jest"
    ]
  },
}
```
3. Use the form of an .eslintrc.* file 

If there are multiple configuration files in the same directory, ESLint will only use one. The priority order is:

.eslintrc.js > .eslintrc.cjs > .eslintrc.yaml > .eslintrc.yml > .eslintrc.json > .eslintrc > package.json

#### root 

Example:
```json=
{
    "root": true // stop searching eslintrc upwards
}
```
#### parser

Example:
```json=
{
    "parser": "@babel/eslint-parser" // Espree as default 
}
```
#### parserOptions
Tells ESLint how you want it to parse your code.

Example:
```json=
{
    "parserOptions": {
        "ecmaVersion": 6, //Specify the version of ECMAScript syntax you want to use
        "sourceType": "module", //"script" (default) or "module" if you use ECMAScript modules (import and export).
        "ecmaFeatures": {
            "jsx": true //enable JSX
        }
    }
}
```

#### extends
A configuration file can extend the set of enabled rules from base configurations.

The extends property value can omit the eslint-config- prefix of the package name.

Example:
```json=
// create-react-app default setting
{
"extends": [
        "react-app",
        "react-app/jest",
	],
}
```
#### plugins
A plugin is an npm package that usually exports rules. 

The plugins property value can omit the eslint-plugin- prefix of the package name.

Example:
```json=
{
    "plugins": ["prettier"]
}
```

#### rules
To define rules are enabled/disabled and at what error level.

- "off" or 0 - turn the rule off
- "warn" or 1 - turn the rule on as a warning (doesn't affect exit code)
- "error" or 2 - turn the rule on as an error (exit code is 1 when triggered)

Example:
```
{
    "rules": {
        "prettier/prettier": "warn",
        "curly": "error",
    }
}
```
#### environment
To defines predefined global variables you’re using. 

Example:
```
{
    "env": {
        "browser": true,
        "node": true,
        "jest": true,
        "es6": true
    }
}
```
### ESLint CLI
`--fix` : fix the files when ESLint can. 

`.`: lints every file present in the codebase

```
{
  "scripts": {
    "lint": "eslint .",
    "lint:fix": "eslint --fix ."
  }
}
```