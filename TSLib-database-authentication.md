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

Here is a basic HTML page that implements authentication with Firebase. *If you will test this code, you must run this HTML page from the webserver. It will not work if you open it through the filesystem.*

**[TestingFirebase/Authentication.html](../blob/master/TestingFirebase/Authentication.html)**
``` HTML
<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8">

  <title>Authentication with firebase</title>
  <meta name="description" content="Authentication with firebase">
  <meta name="author" content="https:\\mnet.si">

  <!-- NOTE 1: Firebase javascript library -->
  <script src="https://www.gstatic.com/firebasejs/7.6.0/firebase-app.js"></script>

  <!-- NOTE 1.1: Firebase authentication javascript library -->
  <script src="https://www.gstatic.com/firebasejs/7.6.0/firebase-auth.js"></script>
</head>

<body>
  <h1>Authentication with firebase</h1>

  <h2 id="info"></h2>

  <button id="btn_login">Login</button>
  <button id="btn_logout">Logout</button>

  <script>
    // IMPORTANT: Do not forget to replace this firebaseConfig object from your database
    // NOTE 2: firebaseConfig object from your firebase settings
    const firebaseConfig = {
      apiKey: "AIzaSyCDp8JslSmYj-phphfZpEpm_TM9eeCUk_Q",
      authDomain: "mysecrets-969e7.firebaseapp.com",
      databaseURL: "https://mysecrets-969e7.firebaseio.com",
      projectId: "mysecrets-969e7",
      storageBucket: "mysecrets-969e7.appspot.com",
      messagingSenderId: "600532802582",
      appId: "1:600532802582:web:3d38be2c5f104cb1"
    };

    // NOTE 3: execute connection
    var myProject = firebase.initializeApp(firebaseConfig);

    // NOTE 4: provider will be google ==> gmail
    var authProvider = new firebase.auth.GoogleAuthProvider();

    document.getElementById('btn_login').onclick = () => {
      firebase.auth().signInWithPopup(authProvider)
        .then((result) => {
          document.getElementById('info').innerHTML = firebase.auth().currentUser.displayName + ' logged in!';
        })
        .catch((err) => {
          document.getElementById('info').innerHTML = 'ERROR: ' + JSON.stringify(err)
        });
    }

    document.getElementById('btn_logout').onclick = () => {
      return firebase.auth().signOut()
      .then(() => {
          document.getElementById('info').innerHTML = 'User logged out'
        })
        .catch((err) => {
          document.getElementById('info').innerHTML = 'ERROR: ' + JSON.stringify(err)
        });
    }
</script>
</body>
</html>
```

With that knowledge is quite easy to create a class that implements authentication.

## TASK 3: Update settings

For authentication, we will need some more settings. 

One of them is language code because Google can show Login screen in different languages, so it is good that we have some sort of mechanism to select language.

The other setting so not so obvious. But it is useful to be able to detect login/logout events. Especially detecting logouts is quite useful. It is easy to react on login because login is initiated by some user action in our system. But logout can be triggered outside our app.   

Luckily Firebase has a callback function that is triggered on any login/logout activity, so we can hook on that and we can prepare a setting with a user-defined function that implements login/logout logic.

```typescript
interface ISettings {
  firebaseConfig: object;
  languageCode: string;
  onAuthChange(user: string | null): void;
}
```

## TASK 4: Implement authentication class

With all that knowledge we can now create a class that implements this IAuthentication interface:

```typescript
import * as Firebase from 'firebase/app';
import 'firebase/auth';

export default class Authentication implements IAuthentication  {
  private settings: ISettings;
  private authProvider: any;
  private onAuthChange: (user: string | null) => void;

  constructor(settings: ISettings) {
    this.settings = settings;

    this.authProvider = new Firebase.auth.GoogleAuthProvider();

    Firebase.auth().languageCode = this.settings.languageCode;
    this.onAuthChange = this.settings.onAuthChange;
    Firebase.auth().onAuthStateChanged((authUser) => {
      authUser ? this.onAuthChange(authUser.email) : this.onAuthChange(null);
    });
  }

  public login(): Promise<boolean> {
    return new Promise((resolve) => {
      return Firebase.auth().signInWithPopup(this.authProvider)
        .then((result) => resolve(true))
        .catch((err) => {
          console.error(err);
          resolve(false);
      });
    });
  }

  public logout(): Promise<boolean> {
    return new Promise((resolve) => {
      return Firebase.auth().signOut()
        .then(() => resolve(true))
        .catch((err) => {
          console.error(err);
          return Promise.resolve(false);
      });
    });
  }
}
```