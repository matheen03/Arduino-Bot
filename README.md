# RoboCircuit Lab (Gamebots Week 14)

Static site: no build step. Files: `index.html`, `css/style.css`, `js/app.js`.

## Publish with GitHub Pages
1. Create a new public repository on github.com.
2. Upload all files, keeping the `css` and `js` folders.
3. Settings > Pages > Source: Deploy from a branch > `main` / `(root)` > Save.
4. After a minute your link is `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

(Netlify alternative: drag the whole folder onto app.netlify.com/drop.)

## Notes
- Teacher button: password login. Leaderboard is only shown inside the teacher panel.
- Race results are saved per browser. Students show the result code to the teacher, who pastes it into the panel.

## Shared teacher-only leaderboard (Firebase, free)
1. console.firebase.google.com > Add project (analytics off).
2. Build > Firestore Database > Create database (production mode).
3. Firestore > Rules: paste the contents of `firestore.rules` > Publish.
4. Build > Authentication > Get started > enable Email/Password. Users tab > Add user (your teacher email + a strong password).
5. Authentication > Settings > Authorized domains > add `YOUR-USERNAME.github.io`.
6. Project settings > Your apps > Web (</>) > register > copy the config into `js/firebase-config.js` (also set `teacherEmail`).
7. Commit and push. Students' results now appear live in the teacher panel; only the logged-in teacher can read or delete them.
Until step 6 is done, the app runs in local mode (per-browser results, hashed password).
