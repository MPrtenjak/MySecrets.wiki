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

Before we even contact Firebase we need to check if a user is logged on and e7she has set a passphrase.

### Helper Property: *__dbRoute*

As I have explained before, we need a hierarchy in our database. So we need some sort of property that will set the position of user data in a database.

Hierarchy is quite arbitrary, so I have selected two step **root/user-id**
