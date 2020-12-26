[Prettier Official Docs](https://prettier.io/docs/en/index.html)


### Install Prettier
```
yarn add -D prettier
```

### Integrating with Linters
 - eslint-config-prettier
 - eslint-plugin-prettier

### Configure Prettier

Use configuration file following the priority belows:

1. A "prettier" key in `package.json`
2. `.prettierrc`
3. `.prettierrc.json`、`.prettierrc.yml`、`.prettierrc.yaml`、 `.prettierrc.json5`
4. `.prettierrc.js`、`.prettierrc.cjs`、`prettier.config.js`、 `prettier.config.cjs` 
5.`.prettierrc.toml` 

#### Common Options
```json=
{
    "semi": true, //add semicolons at the ends of statements
    "tabWidth": 4, //Specify the number of spaces per indentation-level
    "printWidth": 85, //Specify the line length that the printer will wrap on
    "trailingComma": "none" //No trailing commas
}
```