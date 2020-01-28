# Login
* Now let's take advantage of the broilaporate we setup

* Remember we pass in getFirebase and getFirestore to thunk, therefore we also have access to getState, 
  **getFirebase, getFirebase**

* Note: As soon as we pass in thunk as a middleware it gives us 2 functions 
1. ### **dispatch** which dispatch the action after async call 
2. **getState** function which gives us the state of our store

* Since we pass in getFirebase and getFirestore as an extraArgument to thunk we also have access to all firebase and firestore functions

## NOTE: Since we bind react-redux-firebase and redux-firestore we don't have to create any action or reducer and whenever this function is called we have the user details inside firebase auth object


```js
import { LOGIN_USER, SIGN_OUT_USER } from "./authConstants";
import { closeModal } from "../modals/modalActions";

export const login = (creds) => {

  return async (dispatch, getState, { getFirebase, getFirestore }) => {
    const firebase = getFirebase(); //This is where authentication happends

    try {
      await firebase
        .auth()
        .signInWithEmailAndPassword(creds.email, creds.password)
        .then(function(response) {})
        .catch(function(error) {});
      dispatch(closeModal());
    } catch (error) {
      console.log(error.message);
    }
  };
};

```