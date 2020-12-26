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

`.eslintrc.js` > `.eslintrc.cjs` > `.eslintrc.yaml` > `.eslintrc.yml` > `.eslintrc.json` > `.eslintrc` > `package.json`

#### parserOptions
Tells ESLint how you want it to parse your code.
```
{
    "parserOptions": {
        "ecmaVersion": 6, //Specify the version of ECMAScript syntax you want to use
        "sourceType": "module", //"script" (default) or "module" if your code is in ECMAScript modules.
        "ecmaFeatures": {
            "jsx": true //enable JSX
        }
    }
}
```

