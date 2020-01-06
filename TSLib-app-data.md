# TypeScript Library - Application data

### Purpose

When we will write the final application, we will not use just some strings but a more complex structure.

## APP data

The user of our application will have a user interface where he/she will be able to enter: webpage, user name. password and some optional notes. 

With that in mind, it is best to write a structure which will encapsulate that information:

```typescript
interface IWebPageData {
  webPage: string;
  userName: string;
  password: string;
  notes: string;
}
```