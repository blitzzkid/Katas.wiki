# Setup for Test Driven Development
## 1. Create directory
```
mkdir katas
touch katas/problem.js
touch katas/problem.test.js
touch katas/README.md
```

## 2. Install jest as a devDependency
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
## 3. Add watchAll as a script
```
"scripts": {
    "test": "jest",
    "test:watch": "jest --watchAll"
  },
```
## 4. Install es-lint
https://eslint.org/docs/user-guide/getting-started
```
npm install eslint --save-dev
./node_modules/.bin/eslint --init
```

## 5. Install es-lint-plugin-jest
https://www.npmjs.com/package/eslint-plugin-jest
```
npm i eslint-plugin-jest
```