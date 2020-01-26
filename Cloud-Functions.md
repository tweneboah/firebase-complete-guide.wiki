# Creating cloud functions

```js
const functions = require("firebase-functions");
const admin = require("firebase-admin"); //This gives us access to access many services like auth, firestore
admin.initializeApp(functions.config().firebase);

exports.helloWorld = functions.https.onRequest((request, response) => {
  response.send("My first cloud function!");
});

//Create a notification collection
//Since we have configured admin we can use it to create a collection and we will pass the notification object into it

const createNotification = (notification) => {
  return admin
    .firestore()
    .collection("notification")
    .add(notification)
    .then((doc) => {
      console.log("Notification added", doc);
    });
};

exports.projectCreated = functions.firestore
  .document("projects/{projectId}")
  .onCreate((doc) => {
    //doc = the document created
    const project = doc.data(); //Get the actual data

    //Remember that in our project we have a user details attach to the created user so we cann attach their detail to this notification object

    const notification = {
      content: "Added a new project",
      user: `${project.authorFirstName} ${project.authorLastName}`,
      time: admin.firestore.FieldValue.serverTimestamp() //This is from the server
    };
    //Next we have to create a notification collection in our database

    //Now call the createNotification function and pass the notification created above
    return createNotification(notification);
    //We call return because we want to end the response
  });

exports.userJoined = functions.auth.user().onCreate((user) => {
  //doc = represent a single document say user using it id
  // return admin.firestore.collection('users').doc(user.uid) //For this line we are just referencing the user in our collection because it has been already created above so we can receive their name here

  return admin
    .firestore()
    .collection("users")
    .doc(user.uid)
    .get()
    .then((doc) => {
      const newUser = doc.data();

      const notification = {
        content: "Joined the Hicotek",
        user: `${newUser.firstName} ${newUser.lastName}`,
        time: admin.firestore.FieldValue.serverTimestamp()
      };
      return createNotification(notification);
    });
});

```

# How to deploy cloud functions

1. navigate to your project console
2. firebase logout  //if you want to use a different gmail account which associate the project you are working on
3. firebase login
4. firebase init //following the steps
5. firebase deploy --only functions:userJoined 
