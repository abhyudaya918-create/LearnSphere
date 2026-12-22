# LearnSphere

LearnSphere is a responsive learning app for exploring Maths and Science. This rebuild uses plain HTML, CSS and JavaScript, with a browser `localStorage` progress record. It is designed to run as a static site without a build step.

## Run locally

From this folder, start Python's built-in static server:

```sh
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). Stop the server with `Ctrl+C`.

To try the learning and game flows, open a subject, choose a lesson, and try its activity. At the end of a lesson choose **Play Quiz** or **Play Matching**. You can also open **Games** from the header, choose a lesson and game, read the instructions, then start. Refresh a results page to see its saved result.

## Current milestone

Milestones 1–4 and the Firebase Authentication milestone are implemented: shared responsive navigation, dashboard, subject picker, learner profile, six complete lessons with activities, lesson-linked quizzes and matching games, saved progress and rewards, and authentication wiring. Cloud progress sync is not part of this milestone.

Progress is stored in this browser under `learnsphere.progress`. Lessons award 10 XP once. A first completed quiz or matching game for each lesson awards 5 XP; each separately completed replay awards 2 XP. Duplicate saves of the same game attempt do not add XP or count as another attempt. Streaks use local calendar dates and count at most once per day. When signing in, guest progress is merged with any progress saved for that Firebase UID on this browser; neither record is reset. Progress is not uploaded, so signing in on another device will not transfer lesson progress until a later cloud-sync milestone.

The record has a schema version, an XP transaction ledger, completion records and a reward ledger. A small storage adapter contains browser storage access so a future account-backed store can use the same progress API. Existing unversioned records are migrated on read: stored XP and game results are kept, and already completed lessons receive their missing first-completion reward once.

## Firebase Authentication setup

The sign-in screens use the [modular Firebase JavaScript SDK](https://firebase.google.com/docs/web/alt-setup) from Firebase's CDN and Google's [popup sign-in flow](https://firebase.google.com/docs/auth/web/google-signin). The SDK is loaded only after real project settings have been added, so the lesson and game pages continue to work as guest pages before setup. Firebase's web config is public client configuration; it is not a service account key. Never add a service account key or private credential to this project. Authentication access is controlled by the Firebase project and its enabled providers.

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. In **Project settings → General → Your apps**, register a Web app and copy its web configuration.
3. In **Authentication → Sign-in method**, enable **Email/Password** and **Google**. For Google, select the project's support email.
4. In **Authentication → Settings → Authorized domains**, make sure `localhost` and `abhyudaya918-create.github.io` are listed. Add the hostname only, without `https://` or `/LearnSphere/`.
5. The current project config is in `firebase-config.js`. Confirm it matches your Firebase Web app in **Project settings → General → Your apps**. Only use the public web-app config here; never put service-account credentials in a browser app.
6. Serve the project over HTTP (the Python server above is suitable for local testing); do not open the HTML files using `file://`.
7. Open `login.html` or `signup.html` and manually check:
   - Email sign-up, matching-password validation, email login, and incorrect credentials.
   - Google sign-in, Google popup cancellation, and logout.
   - Session persistence after refreshing and reopening the site.
   - Password-reset email and its success/error feedback.
   - Header links when signed out and signed in, including the displayed nickname.
   - Profile redirect when signed out and Profile access when signed in.
   - Subject, lesson, quiz and matching-game access while signed out.
   - Guest XP, lesson completions, achievements and game results after both sign-up and login.
   - No raw password in `localStorage` (Firebase handles the password).

The profile page is protected by the client-side auth state check. There is no Firestore database or cloud progress sync in this milestone. Authentication still depends on the Firebase providers and authorized domains being enabled in the Firebase Console.

For GitHub Pages, set **Settings → Pages → Deploy from a branch → `main` → `/(root)`**. Keep `index.html`, `styles.css`, and the JavaScript modules together at that root. All local page and asset links are relative, so the same files resolve from `/` locally and `/LearnSphere/` on the project site. The `.nojekyll` marker tells Pages to serve the static files directly.

## Project map

- `index.html` — dashboard
- `account.html` — learner profile and saved progress overview
- `login.html`, `signup.html` — Firebase email and Google authentication screens
- `subjects.html` — subject picker
- `lessons.html?subject=maths` — subject lesson list
- `lesson.html?id=fractions` — shared lesson page; the `id` selects one of six lessons
- `games.html?lesson=fractions` — Games hub with the lesson preselected
- `game.html?type=quiz&lesson=fractions` — quiz instructions; `&play=1` begins play
- `game.html?type=matching&lesson=fractions` — matching instructions; `&play=1` begins play
- `styles.css` — shared design system and responsive layouts
- `data.js` — subject and achievement data
- `lesson.js` — shared lesson template and activity interactions
- `games-data.js` — lesson quiz questions and matching pairs
- `games.js`, `game.js` — game selection and gameplay
- `app.js` — shared header and dashboard rendering
- `profile.js` — learner profile, activity summary and local nickname editing
- `progress.js` — versioned local progress service, reward rules and browser storage adapter
- `firebase-config.js`, `auth.js`, `auth-ui.js` — Firebase setup, modular auth operations and shared authentication UI/state
- `subjects.js`, `lessons.js` — page-specific rendering
- `docs/project-notes.md` — architecture and milestone notes
