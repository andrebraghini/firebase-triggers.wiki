Add the `@onFirebaseUserCreate()` decorator to a method to be executed whenever a new user is created in Firebase Authentication.

```ts
import { onFirebaseUserCreate } from 'firebase-triggers';
import { UserRecord } from 'firebase-functions/lib/providers/auth';

class UserCtrl {
    @onFirebaseUserCreate()
    onCreate(user: UserRecord, context) {
        console.log(`${user.displayName} joined us`);
    }
}
```
