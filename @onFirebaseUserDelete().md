Add the `@onFirebaseUserDelete()` decorator to a method to be executed whenever a user is removed from Firebase Authentication.

```ts
import { onFirebaseUserDelete } from 'firebase-triggers';
import { UserRecord } from 'firebase-functions/lib/providers/auth';

class UserCtrl {
    @onFirebaseUserDelete()
    onDelete(user: UserRecord, context) {
        console.log(`${user.displayName} left us`);
    }
}
```