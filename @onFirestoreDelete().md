Add the `@onFirestoreDelete()` decorator to a method to be executed whenever a document is **removed** from the Firestore, in the collection defined as a decorator parameter.

```ts
import { onFirestoreDelete } from 'firebase-triggers';
import { QueryDocumentSnapshot } from 'firebase-functions/lib/providers/firestore';
import { EventContext } from 'firebase-functions';

class TodoCtrl {
    @onFirestoreDelete('todo/{id}')
    onDelete(snapshot: QueryDocumentSnapshot, context: EventContext) {
        // Get an object representing the document. e.g. { title: 'Wash the dishes', time: '12:00' }
        const oldValue = snapshot.data();
        // access a particular field as you would any JS property
        const title = oldValue.title;

        console.log(`Task "${title}" removed`);
    }
}
```