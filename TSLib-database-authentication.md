# TypeScript Library - Authentication

### Purpose

Until now, we haven't yet discussed authentication, but our application will need some sort of authentication. Users will have to login into the application and we will not just let anyone use our app.

It turns out, that we can just use Firebase and Google infrastructure to authenticate the user with his Gmail account.

Not only that, Google/Firebase has even corresponding Gmail login screens which can be accessed as a redirect page or as a popup.

## TASK 1: Interface

Interface for authentication is easy. We need two functions, login and logout. Both returning a promise with boolean value about successful action.

```typescript

interface IAutentication {
  login(): Promise<boolean>;

  logout(): Promise<boolean>;
}
```

## TASK 2: Create a class that implements this interface

In the background, whole processing will go through the authentication object in Firebase, names auth().
