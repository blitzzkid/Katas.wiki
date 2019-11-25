# Setup for Test Driven Development
## 1. Create folder and files
```
mkdir katas
touch katas/problem.js
touch katas/problem.test.js
touch katas/README.md
```
## 2. Install npm
```
npm init -y
```

## 3. Install jest as a devDependency
https://jestjs.io/docs/en/getting-started
```
npm install --save-dev jest
```
Add the following section to your package.json:
```
{
  "scripts": {
    "test": "jest"
  }
}
```
## 4. Add watchAll as a script
```
"scripts": {
    "test": "jest",
    "test:watch": "jest --watchAll"
  },
```
## 5. Install es-lint
https://eslint.org/docs/user-guide/getting-started
```
npm install eslint --save-dev
./node_modules/.bin/eslint --init
```
Your .eslintrc configuration file will also include the line:
```
"extends": "eslint:recommended"
```

## 6. Install es-lint-plugin-jest
https://www.npmjs.com/package/eslint-plugin-jest
```
npm i eslint-plugin-jest --save-dev
```
You can also whitelist the environment variables provided by Jest by adding the following to your `.eslintrc.json`:
```
{
  "env": {
    "jest/globals": true
  }
}
```
Add jest to the plugins section of your `.eslintrc` configuration file. You can omit the eslint-plugin- prefix:
```
{
  "plugins": ["jest"]
}
```
