# TypeScript Library Skeleton

There are a lot of github repositories with pre-prepared typescript library skeletons and we will just pick one.

To build our library and application we will need some JavaScript tools and editors that I will not explain here:
  * [node](https://nodejs.org/en/)
  * [npm](https://www.npmjs.com/)

## STEP 1: Create TypeScript Library

> The source of this step is in sub-folder TSLib/Step1

As the base of our library we will use npm package simply called '[Create TypeScript Library]'(https://www.npmjs.com/package/create-typescript-library).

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

