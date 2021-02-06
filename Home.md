<p align="center">
  <img src="https://github.com/andrebraghini/firebase-triggers/blob/main/doc/firebase-triggers.png" alt="Firebase Triggers" width="500"/>
</p>

<p align="center">
  <i>
    A TypeScript library that provides decorators to link class methods to Firebase Authentication, Firestore and PubSub triggers. 
  </i>
</p>


## Content

1. [Installation](#installation)

2. [Usage](#usage)

3. Decorators

    - [@onFirebaseUserCreate()](https://github.com/andrebraghini/firebase-triggers/wiki/@onFirebaseUserCreate())
    - [@onFirebaseUserDelete()](https://github.com/andrebraghini/firebase-triggers/wiki/@onFirebaseUserDelete())
    - [@onFirestoreCreate()](https://github.com/andrebraghini/firebase-triggers/wiki/@onFirestoreCreate())
    - [@onFirestoreDelete()](https://github.com/andrebraghini/firebase-triggers/wiki/@onFirestoreDelete())
    - [@onFirestoreUpdate()](https://github.com/andrebraghini/firebase-triggers/wiki/@onFirestoreUpdate())
    - [@onFirestoreWrite()](https://github.com/andrebraghini/firebase-triggers/wiki/@onFirestoreWrite())
    - [@onPubSubPublish()](https://github.com/andrebraghini/firebase-triggers/wiki/@onPubSubPublish())
    - [@onPubSubSchedule()](https://github.com/andrebraghini/firebase-triggers/wiki/@onPubSubSchedule())
    - [@onRequest()](https://github.com/andrebraghini/firebase-triggers/wiki/@onRequest())


## Installation

`npm install --save firebase-triggers`


## Usage

Before deploying to Firebase Functions you need to export the methods at the entry point of your application.

The `getFirebaseFunctionListToExport()` method returns an object with the list of methods found in the application.

Iterate the object by exporting each method individually with the property name as in the example below:

```ts
import 'reflect-metadata';
import { getFirebaseFunctionListToExport } from 'firebase-triggers';

// Obtain the "Cloud Functions" found in the code and export each one
const list = getFirebaseFunctionListToExport();
for (const key in list) {
  exports[key] = list[key];
}
```

Cloud Functions will be exported grouped by class.
Assuming you have an `UserCtrl` class with `update()` and `list()` methods, these methods will be exported with the names **user-update** and **user-list** respectively in Cloud Functions.


### Simple example

```ts
import 'reflect-metadata';
import { getFirebaseFunctionListToExport, onFirestoreCreate, onRequest } from 'firebase-triggers';

class MyCtrl {
  @onFirestoreCreate('todo/{id}')
  docWrite(snapshot, context) {
    const data = snapshot.data();
    console.log(`New task added: ${data.title} at ${data.time}`);
  }

  @onRequest('hello-world')
  httpRequest(request, response) {
    response.send('Hello World!');
  }
}

// Obtain the "Cloud Functions" found in the code and export each one
const list = getFirebaseFunctionListToExport();
for (const key in list) {
  exports[key] = list[key];
}
```