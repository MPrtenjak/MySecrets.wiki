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
