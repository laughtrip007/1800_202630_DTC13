# SafeLink

## Overview

SafeLink is a client-side web app that helps people avoid online scams. Users can check whether a link is safe before opening it, read and share scam reports, and ask the community for help when something looks suspicious.

**Theme: Older and Wiser.** Older adults are frequent targets of online scams. SafeLink helps them get "wiser" about scams: results are explained in plain language, tips and real reports show what scams look like, and anyone can ask the community before clicking. The app is designed to be easy to use: large buttons and tap areas, only three tabs (Home, Features, Profile), a confirmation before anything is deleted, and less animation for users who turn it off.

Developed for the COMP 1800 course at BCIT, this project applies User-Centred Design practices and agile project management, and uses Firebase for sign-in and data storage.

---

## Features

- **Check a Link**: paste a URL and get a safe / unsafe result, using the Google Safe Browsing API. The page shows your recent checks (4 at a time, with **Show more**) and how many links you've checked in total.
- **Scam Reports**: browse reports from other users, search them by keyword, and sort by newest, oldest or **most seen**. Tap **I've seen this** on a report you've also run into, save the ones you want to keep, and submit your own.
- **Community Help**: ask a question, rate posts from 1 to 5 stars, and save useful posts. Each post shows its latest comments. Tap a post to open the full comment section, which fills the screen on phones. Posts load 15 at a time.
- **Profile**: change your name and avatar (shape + color). See your link check history, your own reports and questions, and the reports and help posts you saved.
- **Safety tips** on the home page that change automatically.
- **Accounts**: sign up, log in, and reset a forgotten password by email. Every feature needs you to be logged in.
- **Admin page**: admins can pick posts, reports, users or link checks and delete them from inside the app.
- **Privacy**: other users only see your name and avatar, never your email.
- **Safer deletes**: deleting a report, question or comment asks you to confirm first.
- **Mobile-friendly**: on phones, each page has a header with a back button, and the bottom bar links to Home, Features and Profile.

---

## Technologies Used

- **Frontend**: HTML, CSS, JavaScript
- **UI**: [Bootstrap 5](https://getbootstrap.com/) and [Bootstrap Icons](https://icons.getbootstrap.com/)
- **Build Tool**: [Vite](https://vitejs.dev/) (multi-page setup)
- **Backend**: Firebase Authentication and Cloud Firestore
- **Link checking**: [Google Safe Browsing API](https://developers.google.com/safe-browsing)

---

## Usage

To run the application locally:

1. **Clone** the repository.
2. **Install dependencies** by running `npm install` in the project root directory.
3. **Create a `.env` file** in the project root with the Firebase and Safe Browsing keys:
   ```
   VITE_FIREBASE_API_KEY=...
   VITE_FIREBASE_AUTH_DOMAIN=...
   VITE_FIREBASE_PROJECT_ID=...
   VITE_FIREBASE_APP_ID=...
   VITE_SAFE_BROWSING_API_KEY=...
   ```
4. **Set up Firebase** (only needed for a new Firebase project):
   - In **Authentication**, turn on the **Email/Password** sign-in method.
   - In **Firestore Database > Rules**, paste in the contents of [`firestore.rules`](firestore.rules) and click **Publish**. Posting won't work until the rules are published.
5. **Start the development server** by running `npm run dev`.
6. Open the local address shown in your terminal (usually `http://localhost:5173`).

Once the application is running:

1. Sign up or log in.
2. Go to **Features** to check a link, read scam reports, or ask the community.
3. Use the **Save** buttons on reports and help posts, then find them later in **Profile**.
---

## Project Structure

```
1800_202630_DTC13/
├── src/                 # one script per page, plus shared modules
│   ├── app.js           # loaded by every page: Bootstrap, navbars, login check
│   ├── firebase-config.js
│   ├── authentication.js
│   ├── site-navbar.js   # <site-navbar> top bar
│   ├── bottom-nav.js    # <bottom-nav> Home / Features / Profile
│   ├── save-button.js   # shared Save / Saved button
│   ├── saved.js         # saving and unsaving reports and help posts
│   ├── seen.js          # "I've seen this" button on scam reports
│   ├── public-profile.js # the names and avatars shown on posts
│   ├── confirm-dialog.js # "Are you sure?" popup before deleting
│   ├── admin-check.js   # checks whether the user is an admin
│   ├── format.js        # date and time formatting
│   └── ...              # page scripts share the page's name, e.g. community-help.js
├── styles/
│   └── style.css
├── images/
├── *.html               # one file per page (login, main, features, profile, admin, ...)
├── vite.config.js       # list of pages to build
├── FIRESTORE.md         # database structure
├── firestore.rules      # Firestore security rules
├── package.json
└── README.md
```

New pages must be added to the `pages` list in `vite.config.js`. Anything that reads or writes Firestore should follow [`FIRESTORE.md`](FIRESTORE.md).

---

## Contributors

- **Birjot** - student at BCIT in the CST program.
- **Raine Omand** - A student with a good work ethic and determination!
- **Lance** - a BCIT CST Student with a passion for solving problems and creating new things that help make life easier. Fun fact: Plays basketball and loves Pop.
- **Shuhan** - BCIT CST Student with a passion for technology, programming, and building user-friendly applications. Fun fact: Loves soccer, video games, cooking, and exploring new places.

---

## Acknowledgments

- Link safety results come from the [Google Safe Browsing Lookup API (v4)](https://developers.google.com/safe-browsing/v4/lookup-api).
- [Firebase docs](https://firebase.google.com/docs): [password authentication](https://firebase.google.com/docs/auth/web/password-auth), [batched writes](https://firebase.google.com/docs/firestore/manage-data/transactions#batched-writes), [query cursors](https://firebase.google.com/docs/firestore/query-data/query-cursors) and [security rules](https://firebase.google.com/docs/firestore/security/rules-conditions).
- [Bootstrap 5.3 docs](https://getbootstrap.com/docs/5.3/) ([modal](https://getbootstrap.com/docs/5.3/components/modal/), [accordion](https://getbootstrap.com/docs/5.3/components/accordion/)) and [Bootstrap Icons](https://icons.getbootstrap.com/).
- [MDN Web Docs](https://developer.mozilla.org/): [custom elements](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements), [`URL`](https://developer.mozilla.org/en-US/docs/Web/API/URL) and [`env()`](https://developer.mozilla.org/en-US/docs/Web/CSS/env).
- [Vite multi-page apps](https://vite.dev/guide/build#multi-page-app).

**AI use:** Our team used AI tools, including Claude (Anthropic), Grok (xAI), etc., to help plan the Firestore structure, write and debug code, and draft documentation. AI-generated code was reviewed and tested by the team before merging.

---

## Limitations and Future Work

### Limitations

- A "safe" result only means the link isn't on Google's known threat lists. It can't guarantee a site is trustworthy.
- Posts aren't checked before they appear. Admins can remove them afterwards, but users can't flag a post for an admin to look at.
- Deleting a user on the admin page removes their data, but not their login. That has to be done in Firebase Authentication.
- Users can't edit a report or question after posting it, or delete their own account.
- Accessibility features can be further improved.

### Future Work

- Show how many times a link has been checked by other users.
- Let users flag a post or report for admins to review.
- Edit your own posts, and delete your own account.
- Dark mode.

---

## License

This project is licensed under the MIT License.
