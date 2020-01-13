# TypeScript Library - Reading/writing Data

### Purpose

Well :), the purpose is quite obvious. If we want to persist data we have to save it into the database.

## Task 1: Interfaces

First, we will define an interface for database access. The interface is quite straightforward. We have a function save, that saves item to database and we have another function load, that extracts data from the database.

But that is not all. We want our app to have an additional passphrase with which application will encrypt data before save and of course, decrypt data on load.

So we will need:
* Function to detect if we have a new user. A new user is nay user that has no data in a database. That user will have to set an initial passphrase.
* Then we will, of course, need a function that will set a passphrase.
* And lastly we will need a function that will check if the passphrase is valid. The procedure is straight-forward. All we need to do is to read user data and decrypt it with a given passphrase. If we get valid data, then it is ok, else it is not valid passphrase.

```typescript
interface IDatabase {
  save(data: IItem): Promise<object>;
  load(): Promise<object>;

  isNewUser(): Promise<boolean>;
  setPassphrase(passphrase: string): Promise<boolean>;
  checkPassphrase(passphrase: string): Promise<boolean>;
}
```
## TASK 2: Update settings

We have already established, that for settings we need:
* Firebase connection (*firebaseConfig*)
* Language code for displaying correct login screen (*languageCode*)
* Callback function to detect login/logout, especially latter (*onAuthChange*)

But as we have learned in the first chapter (describing Firebase), we are dealing with nosql database and we need some sort of hierarchy. We need a root key under which all data will be saved (*firebaseRoot*).

With that in mind, we now have another property in our settings interface:

```typescript
interface ISettings {
  firebaseConfig: object;
  firebaseRoot: string;
  languageCode: string;
  onAuthChange(user: string | null): void;
}
```

## TASK 3: Implementation

This class is a little bit bigger so I will explain its functions.

### Helper Function: *_checkSaveLoadRequirements*

Before we even contact Firebase we need to check if a user is logged on and he/she has set a passphrase.

### Helper Property: *__dbRoute*

As I have explained before, we need a hierarchy in our database. So we need some sort of property that will set the position of user data in a database.

Hierarchy is quite arbitrary, so I have selected two step **root/user-id**

### Helper Function: *_readFromDB*

As you will see, we will need a read function in three different places:
  * Obviously we will need to read data from DB when user will want to see it
  * Also, when we will check if we got new user we will also need to check if we can read data
  * And the last one is when we will check the password. Password is checked by trying to read and decode data

To satisfy all these different needs function to return an object with different properties:
  * *empty* ~ if data is empty
  * *lastWriteTime* ~ the time that data was written
  * *data* ~ data itself

### Constructor

Just accepts settings and initialize Firebase.

### Function: *save*

* Checks requirements
* Encrypt and save data under **root/user-id** key

### Function: *load*

* Checks requirements
* Decrypt and load data

The rest of the code is quite self-explanatory

## Code

```typescript
import * as Firebase from 'firebase/app';
import 'firebase/auth';
import 'firebase/database';

import AppData from './app-data';
import EncryptingAppData from './encrypting-app-data';

export default class Database implements IDatabase {
  private settings: ISettings;
  private passphrase: string | undefined;

  private encrypting = new EncryptingAppData();

  constructor(settings: ISettings) {
    this.settings = settings;

    Firebase.initializeApp(this.settings.firebaseConfig);
  }

  public save(data: IAppData): Promise<void> {
    try {
      this._checkSaveLoadRequirements();
    } catch (err) {
      console.error(err);
      return Promise.reject(err);
    }

    const curentTime = new Date().toISOString();
    const databaseValue = {
      version: '1.0',
      lastWriteTime: curentTime,
      data: this.encrypting.encrypt(data, String(this.passphrase)),
    };

    return Firebase.database().ref(this.__dbRoute).set(databaseValue);
  }

  public load(): Promise<IAppData> {
    try {
      this._checkSaveLoadRequirements();
    } catch (err) {
      console.error(err);
      return Promise.reject(err);
    }

    return this._readFromDB(true, this.passphrase)
      .then(({ data }) => Promise.resolve(data))
      .catch((err) => {
        console.error(err);
        return Promise.reject(err);
      });
  }

  public isNewUser(): Promise<boolean> {
    return this._readFromDB(false)
      .then((empty) => Promise.resolve(empty))
      .catch((err) => {
        console.error(err);
        return Promise.resolve(false);
      });
  }

  public setPassphrase(passphrase: string): Promise<boolean> {
    this.passphrase = passphrase;
    return Promise.reject(true);
  }

  public checkPassphrase(passphrase: string): Promise<boolean> {
    return this._readFromDB(true, passphrase)
      .then(() => Promise.resolve(true))
      .catch((err) => {
        console.error(err);
        return Promise.resolve(false);
      });
  }

  private get __dbRoute() {
    if (Firebase.auth().currentUser) {
      return `/${this.settings.firebaseRoot}/${Firebase.auth().currentUser?.uid}`;
    }
  }

  private _checkSaveLoadRequirements() {
    if (!Firebase.auth().currentUser) {
      throw new Error('USER_NOT_LOGGED_IN');
    }

    if (!this.passphrase) {
      throw new Error('PASSPHRASE_NOT_SET');
    }
  }

  private _readFromDB(decode: boolean, passphrase?: string): Promise<any> {
    return new Promise((resolve, reject) => {
      return Firebase.database().ref(this.__dbRoute).once('value')
        .then((snapshot) => {
          const snapshotValue = snapshot.val();
          const result = {
            empty: !snapshotValue,
            lastWriteTime: snapshotValue?.lastWriteTime,
            data: new AppData(),
          };

          if (decode) {
            try {
              result.data = this.encrypting.decrypt(snapshotValue.data, String(passphrase));
            } catch (err) {
              reject(err);
            }
          }

          resolve(result);
        });
    });
  }
}
```

