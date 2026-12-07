# Legon Loop

**Legon Loop** is a campus community app for University of Ghana students. It combines an anonymous-to-other-students discussion feed with profiles and Firebase-backed conversations. Share campus updates, ask questions, respond to posts, and optionally attach photos, voice notes, or an approximate location.

## GitHub repository description

> An anonymous campus community for University of Ghana students to share updates, ask questions, and connect through posts, media, and chat.

Suggested GitHub topics: `university-of-ghana`, `campus-community`, `firebase`, `firestore`, `student-app`, `vanilla-javascript`.

## What it does

- **Sign in and create an account** with Firebase Authentication email/password.
- **Browse a live campus feed** with category filters, text search, and Latest/Trending sorting. The feed loads up to the latest 60 posts.
- **Publish anonymously to other students** in Campus life, Question, Confession, Lost & Found, or Opportunity. Posts can include up to 500 characters, a photo, and/or a voice note. Text-only posts are optional when media is attached.
- **Reply to posts** with up to 300 characters and an optional recorded voice note.
- **Vote on posts** with upvotes and downvotes.
- **Save and edit a profile** with a display name, pronouns, major, year, bio, interests, and location.
- **Chat and share voice notes** in Firebase chat rooms. Messages are limited to 2,000 characters.
- **Opt in to approximate location per post.** The app rounds coordinates to a grid of about 1 km before saving.
- **Optionally show an approximate map** for a post when a restricted Google Maps API key is configured.

### Demo and in-progress screens

The **Requests** screen contains sample connection requests; accepting or declining one only changes the on-screen preview and does not send a real request. The **Inbox** begins with sample conversation previews. Chats and messages opened or created by the app are stored in Firebase, but the sample request/inbox content is not a real student connection system.

## Run locally

### Requirements

- Node.js 22 LTS
- Java runtime compatible with the Firebase Firestore emulator (only needed for emulator-based development and tests)
- A modern browser

Install the project's development tools:

```powershell
npm install
```

### Use the configured Firebase project

1. In the Firebase Console for the project configured in `firebase-config.js`, enable **Email/Password** under Authentication, create a Firestore database, and enable Firebase Storage.
2. Deploy the Firestore and Storage rules (see [Deploy Firebase rules](#deploy-firebase-rules)).
3. Start a local static web server:

   ```powershell
   npm run serve
   ```

4. Open <http://127.0.0.1:8765/htmldiary.html>.
5. Create an account or sign in.

The app uses Firebase's configured cloud project by default, including on localhost. Do not open the HTML file directly with a `file://` URL; browser modules and Firebase features need a local HTTP server.

### Use local Firebase emulators

This keeps browser testing separate from the configured cloud project.

1. In a terminal, start Auth, Firestore, and Storage emulators:

   ```powershell
   npm run emulators
   ```

2. In a second terminal, start the static web server:

   ```powershell
   npm run serve
   ```

3. Open <http://127.0.0.1:8765/htmldiary.html?emulator=1> and create a local test account.
4. Stop both terminal processes when finished.

The app connects to emulators only when `emulator=1` is present on a localhost URL. Emulator ports are configured in `firebase.json`.

## Test Firebase rules

Run the Firestore and Storage rules tests:

```powershell
npm test
```

The test script runs the Firebase emulators for the test process and shuts them down afterward. A compatible Java runtime may be required by the Firestore emulator. `npm run test:rules` is an alias for `npm test`.

The tests in `tests/firebase-rules.test.js` cover valid and invalid post creation, profile ownership, chat-room access, and image upload ownership.

## Firebase setup and deployment

### Configure a Firebase project

For your own deployment or fork:

1. Create a Firebase project.
2. Register a Web app and update `firebase-config.js` with that app's Firebase configuration.
3. Enable **Email/Password** in Firebase Authentication.
4. Create a Cloud Firestore database and enable Firebase Storage.
5. Add your hosting domain to Firebase Authentication's authorized domains.
6. Deploy the rules below.

Keep development, test, and production data in separate Firebase projects where possible. The Firebase web configuration is used by the browser app; access control must come from correctly deployed Firebase Security Rules, not from keeping browser configuration values secret.

### Deploy Firebase rules

Install Firebase CLI if needed, authenticate, then deploy the rules to the project you configured:

```powershell
npm install -g firebase-tools
firebase login
firebase deploy --only firestore:rules,storage --project YOUR_FIREBASE_PROJECT_ID
```

The repository's `firebase.json` maps Firestore rules to `firestore.rules`, Storage rules to `storage.rules`, and defines the local emulator ports. Replace `YOUR_FIREBASE_PROJECT_ID` with your Firebase project ID.

### Host the static app

The app consists of static HTML, CSS, JavaScript modules, and image assets. Publish the repository's static files using a static web host, configure the domain as an authorized Firebase Authentication domain, and verify that the host serves `htmldiary.html` and the referenced files. This repository does not currently define a Firebase Hosting deployment target.

### Optional Google Maps

Map sharing is optional; posts can still include approximate coordinates without an embedded map.

1. Create a Google Maps JavaScript API key and enable the **Maps JavaScript API** in Google Cloud. Configure billing as required by Google.
2. Restrict the key to that API and to the exact website referrers used by your deployment. For the local server above, the app uses `http://127.0.0.1:8765/*` or `http://localhost:8765/*`.
3. Put the restricted browser key in `google-maps-config.js` in place of `YOUR_RESTRICTED_GOOGLE_MAPS_API_KEY`.
4. Deploy the Firestore rules before publishing location-enabled posts.

Browser API keys are visible to site visitors. Use API and referrer restrictions; never put a privileged server credential in a browser file.

## Privacy and security

- Authentication is required to read the campus feed, publish, reply, vote, and use chat features.
- Posts are **anonymous to other students in the interface**, but the database stores an `authorId` (Firebase Authentication UID) for rule enforcement. This is not anonymity from Firebase project administrators or anyone with privileged database access. Avoid including identifying information in posts.
- Saved profile documents are readable only by their owner under `firestore.rules`.
- Location is off unless a user opts in for an individual post. The app saves rounded grid-cell coordinates rather than exact coordinates; signed-in readers can see the approximate area.
- Firestore rules validate post categories, lengths, authorship, votes, and approximate-location data. Posts, replies, chat rooms, and Storage objects cannot be deleted through the current rules. Messages support edits and soft deletion by their sender.
- Storage rules allow authenticated reads and owner-only creation under each user's path. Images must be JPEG, PNG, WebP, or GIF and at most 8 MiB; audio must use an allowed audio MIME type and be at most 5 MiB.
- Apply and review the rules in the Firebase Console for the same project the app uses. An unpublished or mismatched ruleset can cause permission errors.

This project is not a substitute for a production privacy, moderation, or abuse-response program. Review the data model, rules, and hosting configuration before opening it to a wider audience.

## Repository layout

| File | Purpose |
| --- | --- |
| `htmldiary.html` | Login and account creation page |
| `phase2.html` | Main app screens, feed, posting, replies, chat, and profile UI |
| `styles.css` | Shared and responsive UI styling |
| `auth.js` | Firebase email/password authentication |
| `userprofile.js` | Profile loading and saving |
| `firebase-app.js` | Firebase initialization and optional emulator connections |
| `firebase-config.js` | Firebase web-app configuration for the selected project |
| `google-maps-config.js` | Optional Google Maps browser API key |
| `firestore.rules` | Firestore access and data validation rules |
| `storage.rules` | Firebase Storage access and upload restrictions |
| `firebase.json` | Firebase rules and emulator configuration |
| `tests/firebase-rules.test.js` | Firestore and Storage rules tests |
| `LEGONLOOP.png`, `University_of_Ghana.png`, `legon-tower-background.jpg` | App branding and page artwork |

## Troubleshooting

| Issue | What to check |
| --- | --- |
| The page is blank or Firebase modules fail to load | Serve the files over HTTP with `npm run serve`; do not open them as `file://`. Check the browser console and network connection. |
| Sign-in or account creation fails | Confirm Email/Password is enabled in Firebase Authentication, the Firebase configuration is correct, and the domain is authorized. |
| Firestore or Storage reports `permission-denied` | Deploy both rulesets to the same Firebase project configured in `firebase-config.js`; confirm Firestore and Storage are enabled. |
| Emulator page connects to the cloud project | Use a localhost URL with `?emulator=1`; check that all three emulators are running on the ports in `firebase.json`. |
| Firestore emulator does not start | Install or select a compatible Java runtime, then retry the emulator command. |
| Voice recording does not work | Allow microphone access and use a secure browser context. `localhost` is supported for local development; ensure the browser supports `MediaRecorder`. |
| Maps do not appear | Confirm the Maps JavaScript API is enabled, the browser key is restricted to the correct API/referrers, and the correct key is in `google-maps-config.js`. |

## License

This project is licensed under the [MIT License](LICENSE).
