# configuring firebase/firestore to rect-redux

```js
import React, { Component } from "react";
import { Grid } from "semantic-ui-react";
import { connect } from "react-redux";
import EventList from "../EventList/EventList";
import { createEvent, updateEvent, deleteEvent } from "../eventActions";
import LoadingComponent from "../../../app/layout/LoadingComponent";
import EventActivity from "../EventActivity/EventActivity";
import { firestoreConnect } from "react-redux-firebase";

class EventDashboard extends Component {
  handleDeleteEvent = (id) => {
    this.props.deleteEvent(id);
  };

  render() {
    const { events, loading } = this.props;
    if (loading) return <LoadingComponent />;
    return (
      <Grid>
        <Grid.Column width={10}>
          <EventList events={events} deleteEvent={this.handleDeleteEvent} />
        </Grid.Column>
        <Grid.Column width={6}>
          <EventActivity />
        </Grid.Column>
      </Grid>
    );
  }
}

//We have to pass any hoc to connect as a parameter
// As soon as we connect firestoreConnect to this component all the data of events in our firestore collection are avaialable in our store without calling any action reducers therefore we cn pass this

//NOTE ABOUT THE DATA COMING OUT OF FIRESTORE

//Timestamp and map object

//time: firestore don't return date as iso string but rather a timestamp(not js object) but parseISO returns a date as iso string so we have to convert timestamp to iso  string so we have to convert it into date format and luckly firestore gives a function to convert which is toDate() ->>> event.date.toDate()

//Map object from firestore. Ideally we use map data type in firestore to store array of webtreemap-symbol-data but this is not a real js array of object so we have to convert it into array of object   Object.values(event.attendees)

const mapState = (state) => ({
  events: state.firestore.ordered.events,
  loading: state.async.loading
});

const actions = {
  createEvent,
  updateEvent,
  deleteEvent
};

export default connect(
  mapState,
  actions
)(firestoreConnect([{ collection: "events" }])(EventDashboard));


```

# Fetching data from firestore / Listening to data from firestore

//We have to pass any hoc to connect as a parameter
// As soon as we connect firestoreConnect to this component all the data of events in our firestore collection are avaialable in our store without calling any action reducers therefore we cn pass this

//NOTE ABOUT THE DATA COMING OUT OF FIRESTORE

//Timestamp and map object

//time: firestore don't return date as iso string but rather a timestamp(not js object) but parseISO returns a date as iso string so we have to convert timestamp to iso  string so we have to convert it into date format and luckly firestore gives a function to convert which is toDate() ->>> event.date.toDate()

//Map object from firestore. Ideally we use map data type in firestore to store array of webtreemap-symbol-data but this is not a real js array of object so we have to convert it into array of object   Object.values(event.attendees)
