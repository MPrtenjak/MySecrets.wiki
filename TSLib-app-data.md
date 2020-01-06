# TypeScript Library - Application data

### Purpose

When we will write the final application, we will not use just some strings but a more complex structure.

## Task 1: Application data

The user of our application will have a user interface where he/she will be able to enter: webpage, user name, password and some optional notes. 

With that in mind, it is best to write a structure which will encapsulate that information:

```typescript
interface IWebPageData {
  webPage: string;
  userName: string;
  password: string;
  notes: string;
}
```

But one web page will not be enough. We will have to implement an array of web page info. Nowadays we are also used to have some sort of backup or. recycle bin for deleted pieces of information.

So we will have some array of active web page info and an array of deleted web page info:

```typescript
interface IAppData {
  pages: IWebPageData[];
  trash: IWebPageData[];
}
```

## Task 2: Encryption application data

We have written functions for encrypting string, but now we have to extend that functions to encrypt real application data.

As we are using JavaScript it is quite common to use JSON as data representation. So we can stringify JSON object and encrypt it with function for encrypting strings.

But not only that. When we try to decrypt a string we will be able to detect if the user gave the correct password. If the password will not be correct we will decrypt a string into something that is not JSON or not be able to decrypt string at all.

### Task 2.1: Interface

And again we have a function - encrypt - expecting application data, password returning an encrypted string. On the other hand, there is a function expecting encrypted string and returning application data.

```typescript

interface IEncryptingAppData {
  encrypt(plainMessage: IAppData, password: string): string;

  decrypt(encryptedMessage: string, password: string): IAppData;
}
```

### Task 2.2: Implementation

Implementation is straight forward. 

#### Encryption:

1. Convert JSON to string
2. Encode string

#### Decryption

1. Decrypt string to string
2. Try to parse a decrypted string into JSON

```typescript
import Encrypting from './encrypting';

export default class CryptingItems implements IEncryptingAppData {
  public encrypt(plainMessage: IAppData, password: string): string {
    const jsonString = JSON.stringify(plainMessage);

    const crypting = new Encrypting();
    return crypting.encrypt(jsonString, password);
  }

  public decrypt(encryptedMessage: string, password: string): IAppData {
    const crypting = new Encrypting();
    const val = crypting.decrypt(encryptedMessage, password);

    return JSON.parse(val);
  }
}
```

### Task 2.3: Testing