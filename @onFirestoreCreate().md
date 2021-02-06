Add the `@onFirestoreCreate()` decorator to a method to be executed whenever a new document is **created** in Firestore, in the collection defined as a decorator parameter.

```ts
import { onFirestoreCreate } from 'firebase-triggers';
import { QueryDocumentSnapshot } from 'firebase-functions/lib/providers/firestore';
import { EventContext } from 'firebase-functions';

class TodoCtrl {
    @onFirestoreCreate('todo/{id}')
    ocCreate(snapshot: QueryDocumentSnapshot, context: EventContext) {
        // Get an object representing the document. e.g. { title: 'Wash the dishes', time: '12:00' }
        const newValue = snapshot.data();
        // access a particular field as you would any JS property
        const title = newValue.title;
        const time = newValue.time;

        console.log(`New task added: ${title} at ${time}`);
    }
}
```