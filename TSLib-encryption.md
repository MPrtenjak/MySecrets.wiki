# TypeScript Library - Encryption

### Purpose

The main purpose of our application is to encrypt data on the user device and send only encrypted data over the wire to the database.

Encrypting data is a tricky business and if you are not doing it right it will be easy to break encryption. So it is best to use some sort of standard library which was tested and used by others.

## Task 1: Adding crypto-js

For encrypting/decrypting we will use crypto-js library, so we have to add it to the library. Because we will use TypeScript it is best to also add type definitions:

```npm
npm install crypto-js @types/crypto-js
```

## Task 2: Creating functions for encrypting and decrypting data

### Subtask 2.1: Creating interfaces

The interface for encrypting purpose is quite straightforward. All we need are two functions. First one - encrypting - will receive some text (string), password and will return encrypted text. The second one - decrypting - will receive encrypted text, password and will return plain text.

```typescript
interface IEncrypting {
  encrypt(plainMessage: string, password: string): string;

  decrypt(encryptedMessage: string, password: string): string;
}
```

### Subtask 2.2: Creating class

Now that we have an interface, we can create corresponding class implementing this interface.

```typescript
export default class Encrypting implements IEncrypting {
  public encrypt(plainMessage: string, password: string): string {
    throw new Error('Method not implemented.');
  }

  public decrypt(encryptedMessage: string, password: string): string {
    throw new Error('Method not implemented.');
  }
}
```

### Subtask 2.3: Creating test

Now it is time to create a test and expect it to fail.

> NOTE: This is not a tutorial about [TDD](https://en.wikipedia.org/wiki/Test-driven_development), so from now on I will not explain the whole development process but just explain the code.

```typescript
import 'jest';

import Encrypting from './Encrypting';

describe('encrypting test', () => {
  test('basic test', () => {
    const plainText = 'thi is some text';
    const password = 'this is password';

    const encrypting = new Encrypting();

    const encryptedText = encrypting.encrypt(plainText, password)
    const result = encrypting.decrypt(encryptedText, password);

    expect(result).toBe(plainText);
  });
});
```

### Subtask 2.4: Writing real code for encrypting/decrypting

As we are using crypto-js library we can just use some bulletproof code:

```typescript
import CryptoJS from 'crypto-js';

const keySize: number = 256;
const iterations: number = 100;

export default class Encrypting implements IEncrypting {
  public encrypt(plainMessage: string, password: string): string {
    const salt = CryptoJS.lib.WordArray.random(128 / 8);

    const key = CryptoJS.PBKDF2(password, salt, {
      keySize: keySize / 32,
      iterations,
    });

    const iv = CryptoJS.lib.WordArray.random(128 / 8);

    const encrypted = CryptoJS.AES.encrypt(plainMessage, key, {
      iv,
      padding: CryptoJS.pad.Pkcs7,
      mode: CryptoJS.mode.CBC,
    });

    return salt.toString() + iv.toString() + encrypted.toString();
  }

  public decrypt(encryptedMessage: string, password: string): string {
    const salt = CryptoJS.enc.Hex.parse(encryptedMessage.substr(0, 32));
    const iv = CryptoJS.enc.Hex.parse(encryptedMessage.substr(32, 32));
    const encrypted = encryptedMessage.substring(64);
    const key = CryptoJS.PBKDF2(password, salt, {
      keySize: keySize / 32,
      iterations,
    });

    const decrypted = CryptoJS.AES.decrypt(encrypted, key, {
      iv,
      padding: CryptoJS.pad.Pkcs7,
      mode: CryptoJS.mode.CBC,
    });

    return decrypted.toString(CryptoJS.enc.Utf8);
  }
}
```

### Subtask 2.5: Writing real test for encrypting/decrypting

To test our new functions it is best to just feed it with random data, so we are not making the mistake of testing just some concrete implementations.

### Subtask 2.5.1: Helper function for creating a random string

To test encryption on random strings we need a function for creating random strings:

```typescript
function randomCharacter(): string {
  const chars = '0123456789abcdefghijklmnopqurstuvwxyzABCDEFGHIJKLMNOPQURSTUVWXYZ';
  return chars.substr( Math.floor(Math.random() * 62), 1);
}

export default class Helpers {
  public static randomString(size: number): string {
    let str = '';

    for (let i = 0; i < size; i++) {
        str += randomCharacter();
    }

    return str;
  }
}
```

With this helper function we can now write some real tests:

```typescript
import 'jest';

import Encrypting from './encrypting';
import Heplers from './helpers';

describe('encrypting test', () => {
  test('Normal message should be encrypted', () => {
    const testCases = 5;

    for (let t = 0; t < testCases; t++) {
      const message = Heplers.randomString(3000);
      const pwd = Heplers.randomString(27);

      const crypting = new Encrypting();
      const encMessage = crypting.encrypt(message, pwd);
      const decMessage = crypting.decrypt(encMessage, pwd);

      expect(decMessage).toBe(message);
    }
  });

  test('Error on decrypting should throw error', () => {
    const message = Heplers.randomString(3000);
    const pwd = Heplers.randomString(27);

    const crypting = new Encrypting();
    expect(() => { crypting.decrypt(message, pwd); }).toThrowError();
  });
});
```

> NOTE: Here we could also test some special cases when text or password is empty or something like that, but I think that this is not the problem of the library. We will have to check arguments before calling these functions!