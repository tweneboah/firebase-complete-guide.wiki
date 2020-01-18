```js

/** @format */

const cafeList = document.querySelector("#cafe-list");
const form = document.querySelector("#add-cafe-form");
// create element & render cafe
function renderCafe(doc) {
  let li = document.createElement("li");
  let name = document.createElement("span");
  let city = document.createElement("span");

  li.setAttribute("data-id", doc.id);
  name.textContent = doc.data().name;
  city.textContent = doc.data().city;

  li.appendChild(name);
  li.appendChild(city);

  cafeList.appendChild(li);
}

//GET DATA

db.collection("cafes")
  .get()
  .then((snapshot) => {
    snapshot.docs.forEach((doc) => {
      console.log(doc);
      renderCafe(doc);
    });
  });

// saving data
form.addEventListener("submit", (e) => {
  e.preventDefault();
  db.collection("cafes").add({
    name: form.name.value,
    city: form.city.value
  });
});

//DELETE

const deleteData = (id) => {
  db.collection("cafes") //This means we are getting all data from cafes table/collection
    .doc(id) //This returns a single document
    .delete();
  // .doc() is use to find a single document
};

//QUERY DATA

//Retrieving a data with city = kumasi

db.collection("cafes")
  .where("city", "==", "Kumasi")
  // .where("money", "<", "90")
  .get()
  .then((snapshot) => {
    snapshot.docs.forEach((doc) => {
      return doc;
    });
  });

//ORDERING: Arranging in alphabetical order or by location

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

//REAL TIME DATABASE

//UPDATING

db.collection("cafes")
  .doc(id)
  .update({ name: "Emmanue", age: 31, city: "kumasi" });

```