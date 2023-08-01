## Security rules

Current security rules allow **all authenticated** users to read or write to Cloud Firestore Database.  
Devnote: you should **always** use [queries](https://firebase.google.com/docs/firestore/query-data/queries) and compare the Firebase Authentication User's UID with the document's `user_id` field and provide only the data that belongs to the user.