# Import the necessary modules

```js
// Firebase App (the core Firebase SDK) is always required and must be listed first
import * as firebase from "firebase/app";

// If you enabled Analytics in your project, add the Firebase SDK for Analytics
import "firebase/analytics";

// Add the Firebase products that you want to use
import "firebase/auth"; //Authentication
import "firebase/firestore"; //Database
```

# Configure firebase

```js

// Initialize Cloud Firestore through Firebase

const firebaseConfig = {
  apiKey: "AIzaSyC_w76EQRZZfrMfeRNthiFB-i6sqqiMLqE",
  authDomain: "react-redux-firebase-tod-9953e.firebaseapp.com",
  databaseURL: "https://react-redux-firebase-tod-9953e.firebaseio.com",
  projectId: "react-redux-firebase-tod-9953e",
  storageBucket: "react-redux-firebase-tod-9953e.appspot.com",
  messagingSenderId: "1061497709689",
  appId: "1:1061497709689:web:30457cecc7ddec1fa6a0a8",
  measurementId: "G-78KW7BQ622"
};

// Initialize Firebase
firebase.initializeApp(firebaseConfig);

const  db = firebase.firestore();
const googleAuthProvider = new firebase.auth.GoogleAuthProvider();

```

# Export the necessary firebase functions

```js
export {
 firebase, 
 db,
googleAuthProvider
 };
```



# Read DATA
* cafes represent our table/collection

```js
db.collection("cafes")
  .get()
  .then((snapshot) => {
    snapshot.docs.forEach((doc) => {
      console.log(doc);
      renderCafe(doc);
    });
  });
```

# UPDATING

```js
db.collection("cafes")
  .doc(id)
  .update({ name: "Emmanue", age: 31, city: "kumasi" });

```

# Create Data

```js
  db.collection("cafes").add({
    name: form.name.value,
    city: form.city.value
  });
```

# Delete Data

```js
const deleteData = (id) => {
  db.collection("cafes") //This means we are getting all data from cafes table/collection
    .doc(id) //This returns a single document
    .delete();
  // .doc() is use to find a single document
};
```


# Querying Data

### Retrieving a data with city = kumasi

```js
db.collection("cafes")
  .where("city", "==", "Kumasi")
  // .where("money", "<", "90")
  .get()
  .then((snapshot) => {
    snapshot.docs.forEach((doc) => {
      return doc;
    });
  });
```


# ORDERING: Arranging in alphabetical order or by location

```js
db.collection("cafes")
  .orderedBy("name")
  .get()
  .then((snapshot) => {
    snapshot.docs.forEach((doc) => {
      return doc;
    });
  });

//METHOD 2

db.collection("cafes")
  .where("city", "==", "Kumasi")
  .orderedBy("name")
  .get()
  .then((snapshot) => {
    snapshot.docs.forEach((doc) => {
      return doc;
    });
  });
```


