# Connecting This Website to Firebase

The website is portable by default. It works as a single static `index.html`
file and stores admin edits in the current browser with `localStorage`.

It is also Firebase-ready. The database layer in `index.html` can sync the
same `DB` object to Firestore once you add your Firebase web app config.

## Where to configure Firebase

Open `index.html` and search for:

```js
const FIREBASE_CONFIG = null;
```

Replace `null` with the config from Firebase Console -> Project Settings ->
General -> Your apps -> Web app:

```js
const FIREBASE_CONFIG = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

After that, the site will dynamically load Firebase SDK modules, read the
Firestore document `site/main`, and save admin changes there.

## What is stored

The current implementation stores the complete site database as one Firestore
document:

- Collection: `site`
- Document: `main`
- Data: courses, gallery, leadership profiles, events, admissions,
  scholarship applications, contact messages, settings, and admin credential
  hash metadata.

The browser still keeps a local copy as a fallback, so the website remains
usable if Firestore cannot load.

## Firestore setup

1. Create a Firebase project.
2. Create a Firestore Database.
3. Start with production mode.
4. Add rules.

For short testing only:

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /site/main {
      allow read: if true;
      allow write: if true;
    }
  }
}
```

For production, enable Firebase Authentication and restrict writes:

```js
allow write: if request.auth != null;
```

Client-side password checks alone are not enough for durable production
security because browser code can be inspected. Firebase Authentication plus
Firestore rules is the proper long-term protection for admin writes.

## Storage note

Gallery and leadership photos are currently saved as Base64 text inside the
database object. This keeps the website portable, but large photo collections
can make the Firestore document grow quickly. For a larger production site,
move uploaded images to Firebase Storage and save only their download URLs in
Firestore.

## Summary

| Mode | Behavior |
|---|---|
| Default portable mode | Uses `localStorage`, works without Firebase setup |
| Firebase configured | Loads/saves the same DB object to Firestore `site/main` |
| Firebase unavailable | Falls back to local browser storage |

