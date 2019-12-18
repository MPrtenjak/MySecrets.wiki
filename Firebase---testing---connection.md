# Connect to Firebase with JavaScript

By now we are ready to write some HTML/Javascript and test our new database.

> 1. You can download empty HTML 5 page form (https://www.sitepoint.com/a-basic-html5-template/)
> 1. Connection to firebase is described in Firebase help: https://firebase.google.com/docs/web/setup
> 1. The code is avliable in project subdirectory **TestingFirebase/Connection.html**

**Note 1:** To use Firebase we need Firebase library

**Note 2:** There are many firebase instances so we have to provide correct project settings. **!!INSERT YOUR firebaseConfig!!**

**Note 3:** We connect to Firebase by executing **initializeApp** function

**Note 4:** On successful connect, we can get some project info

**TestingFirebase/Connection.html**
``` HTML
<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8">

  <title>Firebase connection</title>
  <meta name="description" content="Connecting to Firebase">
  <meta name="author" content="https:\\mnet.si">

  <!-- NOTE 1: Firebase javascript library -->
  <script src="https://www.gstatic.com/firebasejs/7.6.0/firebase-app.js"></script>
  <script src="https://www.gstatic.com/firebasejs/7.6.0/firebase-firestore.js"></script>
</head>

<body>
  <h1 id="info">Connecting to database...</h1>

  <!-- IMPORTANT: Do not forget to replace this firebaseConfig object from your database -->
  <!-- NOTE 2: firebaseConfig object from your firebase settings -->
  <script>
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

    // NOTE 4: display project name
    document.getElementById('info').innerHTML = 'projectId: ' + myProject.options_.projectId
  </script>

</body>
</html>
```

If you open this HTML page (**TestingFirebase/Connection.html**), you will se something like:

*** 
My project name: mysecrets-969e7
