# Writing data

Now that we know how to connect to firebase it is time to write some data.

Procedure is quite simple and straightforward.

1. Connect to firebase
2. Get database object
3. Prepare data
4. Prepare key for storing data
    * Firebase realtime database is key-value database so you have to define the key by which data will be accessible
    * Keys are hierarchical so there can be keys under keys
    * Keys are separated by character '/', like *'users/data/names'* etc...
    * You can read all about that in firebase help
6. Call set function and receiving a promise
7. Wait for promise to finish

Important notes:

**Note 1.1:** For writing/reading data you have to reference database object

**[TestingFirebase/WriteData.html](../../blob/master/TestingFirebase/WriteData.html)**
``` HTML
<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8">

  <title>Firebase write data</title>
  <meta name="description" content="Connecting to Firebase">
  <meta name="author" content="https:\\mnet.si">

  <!-- NOTE 1: Firebase javascript library -->
  <script src="https://www.gstatic.com/firebasejs/7.6.0/firebase-app.js"></script>

  <!-- NOTE 1.1: Firebase database javascript library -->
  <script src="https://www.gstatic.com/firebasejs/7.6.0/firebase-database.js"></script>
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

    // NOTE 3: connect
    var myProject = firebase.initializeApp(firebaseConfig);

    // NOTE 4: prepare data
    var data = {
      name: 'Matjaz',
      web: 'https://mnet.si',
      mail: 'info@mnet.si'
    }

    // NOTE 5: set data key ~ storage location
    var key = 'my-data/user/matjaz'

    // NOTE 6: Execute write operation
    firebase.database().ref(key).set(data)
      .then(() => document.getElementById('info').innerHTML = 'Writing done!')
      .catch((err) => document.getElementById('info').innerHTML = 'Error: ' + err)
  </script>
</body>
</html>
```

## Review of data

By opening WriteData.html you are sending data to firebase server and after that, you can expect it in firebase console.

1. Open firebase console
2. Open your project
3. Go to Realtime database
4. Goto 'Data' section
5. Expand data

You should see something like that

[[images/firebase/firebase-writing-1.png]]



