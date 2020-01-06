# TypeScript Library Skeleton

There are a lot of github repositories with pre-prepared typescript library skeletons and we will just pick one.

To build our library and application we will need some JavaScript tools and editors that I will not explain here:
  * [node](https://nodejs.org/en/)
  * [npm](https://www.npmjs.com/)

## STEP 1: Create TypeScript Library

> The source of this step is in sub-folder [TSLib/Step1](../../blob/master/TSLib/Step1)

As the base of our library we will use npm package simply called '[Create TypeScript Library](https://www.npmjs.com/package/create-typescript-library)'.

### 1.1 Create empty skeleton

Go to command prompt and execute command:

```node
> npx create-typescript-library
```

After few seconds we will answer some questions

`? What's the name of your library?` **mysecrets**

`? Great! What does mysecrets do?` **Store sensitive data on web**

`? Should we use MIT license?` **MIT**

`? Is mysecrets a NodeJS executable?` **No**

`? How do you want to manage code dependencies?` **npm**

`? How do you want to compile your codes?` **tsc**

`? Let's use typescirpt compiler! Which consumer you are targeting?` **es6**

`? Should we include tests for the library?` **Yes**

`? Sure! Which test runner should we use?` **jest**

`? Should we include tslint for the library?` **Yes**

`? Should we include a demo directory for the library?` **No**

`? Sounds good. Now, who are you?` **xxx**

### 1.2 Install required modules

After soures are created we have to install dependencies

```node
npm install
npm audit fix
```

### 1.3 inspect package.json

If we open _package.json_ we can see commands available to us:
* __dev__
* __dev:watch__
* __tslint__
* __build__
* __test__
* __test:coverage__ and 
* __clean__

```javascript
  "scripts": {
    "dev": "npm run tslint && tsc -m es6 --outDir dist",
    "dev:watch": "nodemon --exec 'npm run dev || exit 1'",
    "tslint": "tslint --project .",
    "build": "npm run dev && uglifyjs ./dist/mysecrets.js -o ./dist/mysecrets.min.js",
    "test": "npm run clean && jest && npm run clean",
    "test:coverage": "npm run clean && jest --coverage && npm run clean",
    "clean": "rm -rf dist"
  },
```

#### Small problem on Windows systems

If you are using Windows operating system, there is a problem because cmd does not have __rm__ command. So there is an option to replace __rm --rf dist__ with __rd /q/s dist__, but that command will not work on linux systems.

So better option is to install and use node package rimraf.

```node 
npm i rimraf -D
```

And replacing clean command with:

```javascript
  "clean": "rimraf dist"
```
## STEP 2: First test empty library

### Another problem 

If I run command:

```npm
npm test
```
I get errors, stating that something is missing:

```npm
  ● Test suite failed to run

    TypeScript diagnostics (customize using `[jest-config].globals.ts-jest.diagnostics` option):
    tests/tsc.test.ts:1:22 - error TS2307: Cannot find module 'child_process'.
```
To resolve an issue I have updated some development packages and redefine npm scripts:

#### packages

```javascript
  "devDependencies": {
    "@types/jest": "^23.3.7",
    "@types/node": "^13.1.2",
    "jest": "^23.6.0",
    "nodemon": "^1.17.5",
    "rimraf": "^3.0.0",
    "ts-jest": "^23.10.4",
    "tslint": "^5.10.0",
    "typescript": "^3.7.4",
    "uglify-js": "^3.4.9"
  },
```

#### scripts

```javascript
  "scripts": {
    "dev": "npm run tslint && tsc",
    "dev:watch": "nodemon --exec 'npm run dev || exit 1'",
    "tslint": "tslint --project .",
    "build": "npm run clean && npm run dev",
    "test": "jest src",
    "test:coverage": "jest src --coverage",
    "test-all": "npm run clean && jest && npm run clean",
    "test-all:coverage": "npm run clean && jest --coverage && npm run clean",
    "clean": "rimraf dist"
  },
```

## STEP 3: Test empty library

Now you can test all scripts and they should work:

```node
npm run dev
npm run tslint
npm run build
npm run test
npm run test:coverage
npm run test-all
npm run test-all:coverage
npm run clean
```