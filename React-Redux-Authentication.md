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
  return async (dispatch, getState, { getFirebase }) => {
    const firebase = getFirebase();
    try {
      await firebase
        .auth()
        .signInWithEmailAndPassword(creds.email, creds.password);
      dispatch(closeModal());
    } catch (error) {
      console.log(error);
      throw new SubmissionError({
        _error: "Wrong password/Email"
      });
    }
  };
};

```
# Let's see what is inside the firebase auth object
```js
* uid: ie98392o2w2w
* displayName: null
* photoURL: http://www.kajdkdjksmds
* email: a@gmail.com
```
* These are the fields we are limited to even the displayName is always empty

* Also remember that we pass in authReducer as auth to our store from authReducer

# Populating the auth details to navbar

## withFirebase()

```js
import React, { Component, Fragment } from "react";
import { connect } from "react-redux";
import { Menu, Container, Button } from "semantic-ui-react";
import { NavLink, Link, withRouter } from "react-router-dom";
import SignedOutMenu from "../Menus/SignedOutMenu";
import SignedInMenu from "../Menus/SignedInMenu";
import { openModal } from "../../modals/modalActions";
import { logout } from "../../auth/authActions";
import { withFirebase } from "react-redux-firebase";

const mapState = (state) => ({
  auth: state.firebase.auth
});

const actions = {
  openModal,
  logout
};

class NavBar extends Component {
  handleSignIn = () => {
    this.props.openModal("LoginModal");
  };

  handleRegister = () => {
    this.props.openModal("RegisterModal");
  };

  handleSignOut = () => {
    this.props.firebase.logout();
    this.props.history.push("/");
  };

  render() {
    const { auth } = this.props;
    const authenticated = auth.isLoaded && !auth.isEmpty;
    return (
      <Menu inverted fixed="top">
        <Container>
          <Menu.Item as={NavLink} exact to="/" header>
            <img src="/assets/logo.png" alt="logo" />
            Re-vents
          </Menu.Item>
          <Menu.Item as={NavLink} exact to="/events" name="Events" />
          {authenticated && (
            <Fragment>
              <Menu.Item as={NavLink} to="/people" name="People" />
              <Menu.Item as={NavLink} to="/test" name="Test" />
              <Menu.Item>
                <Button
                  as={Link}
                  to="/createEvent"
                  floated="right"
                  positive
                  inverted
                  content="Create Event"
                />
              </Menu.Item>
            </Fragment>
          )}

          {authenticated ? (
            <SignedInMenu signOut={this.handleSignOut} auth={auth} />
          ) : (
            <SignedOutMenu
              signIn={this.handleSignIn}
              register={this.handleRegister}
            />
          )}
        </Container>
      </Menu>
    );
  }
}

export default withRouter(withFirebase(connect(mapState, actions)(NavBar)));

//withFirebase: This gives us  all the  firebase data and functions  to our component . When look at the props in our NavBar this is what you will see

// app
// app

// apps
// [{…}]
// auth
// serviceNamespace
// confirmPasswordReset
// confirmPasswordReset
// createUser
// createUser

// default
// {INTERNAL: {…}, SDK_VERSION: "6.6.2", User: Q, __es…}
// deleteFile
// deleteFile
// firestore
// serviceNamespace

// helpers
// {createUser: createUser, confirmPasswordReset: conf…}
// initializeApp
// linkWithCredential
// linkWithCredential
// login
// login
// logout
// logout
// promiseEvents
// promiseEvents
// push
// push
// pushWithMeta
// pushWithMeta
// ref
// ref
// reloadAuth
// reloadAuth
// remove
// remove
// resetPassword
// resetPassword
// set
// set
// setWithMeta
// setWithMeta
// signInWithPhoneNumber
// storage
// serviceNamespace
// unWatchEvent
// unWatchEvent
// uniqueSet
// uniqueSet
// update
// update
// updateAuth
// updateAuth
// updateEmail
// updateEmail
// updateProfile
// updateProfile
// updateWithMeta
// updateWithMeta
// uploadFile
// uploadFile
// uploadFiles
// uploadFiles
// verifyPasswordResetCode
// verifyPasswordResetCode
// watchEvent
// watchEvent

```