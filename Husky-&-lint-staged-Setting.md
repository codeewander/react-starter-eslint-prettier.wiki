To run ESLint and Prettier before each commit or each push, we can use Git hooks tool - `husky`. But we only want to lint files that will be committed instead of all our codebase, so we need `lint-staged`.  

### Documents

[Husky Official Docs](https://typicode.github.io/husky/#/)

[lint-staged github](https://github.com/okonet/lint-staged)

### Install
```
yarn add -D husky lint-staged
```

.package.json
```
{
    
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged"
    }
  },
  "lint-staged": {
    "*.+(js|jsx)": ["eslint --fix", "git add"],
    "*.+(json|css|md)": ["prettier --write", "git add"]
  }
}
```
Here we use ESLint to lint and format JS and JSX files. We also use Prettier to format json, css and markdown files. 