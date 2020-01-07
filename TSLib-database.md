# TypeScript Library - Application data

### Purpose

Now that we know how to encrypt data it is time to connect to the database. We have already seen how to use Firebase, but now we will write some code to really store and encrypt data into the database.

## Task 1: Reference Firebase

Before our library can use Firebase we have to reference it.

```npm
npm install firebase
```

## Task 2: Interfaces

First, we will define an interface for database access. The interface is quite straightforward. We have a function save, that saves item to database and we have another function load, that extracts data from the database.

```typescript

interface IDatabase {
  save(data: IAppData): Promise<void>;
  load(): Promise<IAppData>;
}
```

## Task 3: Settings

If we think about it, about Database class, we realize that we will have to set some settings, some connection string, for connection to Firebase. And that settings well be known in runtime, not design time. That is why we will have to give this data with a constructor.

But what kind of settings are we gonna give? Well, it is just an object that Firebase expects and that we have seen when I have described Firebase in chapter 1.

```typescript
interface ISettings {
  firebaseConfig: object;
}
```
