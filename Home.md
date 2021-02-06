<p align="center">
  <img src="https://github.com/andrebraghini/firebase-triggers/blob/main/doc/firebase-triggers.png" alt="Firebase Triggers" width="500"/>
</p>


Firebase Triggers is a TypeScript library that provides decorators to link class methods to Firebase Authentication, Firestore and PubSub triggers. 

To define Firebase Functions triggers, just add the desired decorator on the method, not forgetting to import the decorator:

e.g. `import { onRequest } from 'firebase-triggers';`