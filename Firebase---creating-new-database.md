# Creating new database

Before using Firebase as database we will have to create a database which we will achieve in few steps.

## Step one - Firebase home page

* Go to Firebase homepage (https://firebase.google.com/),
* log-in with your gmail account,
* select 'Create a project'

[[images/firebase/firebase-step-1.png]]

## Step two - Creating new project

After selecting action 'Create a project', you will have to:

* define 'Project name'
* select 'Project ID'
* select server location
* and few google options

[[images/firebase/firebase-step-2.png]]

## Step three - Creating new database

Firebase projects can have different elements and database is just one of them.

On top of the screen you will see your project name and there you can select to **create new 'Realtime database'**

[[images/firebase/firebase-step-3.png]]
[[images/firebase/firebase-step-4.png]]

## Step three - Defining permissions for database

When you develop an application it is quite common to loosen up permissions and allow "everything", so you don't have problems. And that is exactly what we will do. We will say that everyone who knows our database ID will be able to write and read from it.

**So we will start in test mode.**

[[images/firebase/firebase-step-5.png]]

**After we develop our new app, we will restrict permissions.**

