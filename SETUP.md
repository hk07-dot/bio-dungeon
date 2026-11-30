# Biology Dungeon: Live Class setup (about 15 minutes, free)

This version works like Kahoot. You create a class and get a 6-digit Game PIN. Students open the link, type the PIN and a nickname, and play. **Students need no account.** Their progress appears live on your leaderboard and class dashboard.

You need two free things: a **Firebase project** (stores the class data) and a place to **host** `index.html` (GitHub Pages or Netlify).

---

## 1. Create the Firebase project
1. Go to https://console.firebase.google.com and click **Create a project**. Any name works, e.g. `bio-dungeon`. You can turn Google Analytics off.
2. **Turn on anonymous sign-in** (this is what lets students join without an account):
   Build → **Authentication** → Get started → **Sign-in method** → **Anonymous** → Enable → Save.
3. **Create the database:**
   Build → **Realtime Database** → Create database → location **Singapore (asia-southeast1)** → start in **locked mode**.
4. **Add the security rules:** in Realtime Database, open the **Rules** tab, delete what's there, paste the contents of `database.rules.json`, then click **Publish**.

## 2. Connect the game to Firebase
1. Click the gear icon → **Project settings** → General → *Your apps* → click the **Web `</>`** icon → register the app (no hosting needed).
2. Firebase shows a `firebaseConfig` block. Open `index.html`, search for `FIREBASE_CONFIG`, and copy in these five values: `apiKey`, `authDomain`, `databaseURL`, `projectId`, `appId`.
   - If `databaseURL` is missing, copy it from the top of the Realtime Database page (it looks like `https://bio-dungeon-default-rtdb.asia-southeast1.firebasedatabase.app`).
   - The API key is safe to put in the page. Firebase web keys are public by design, and the security rules protect the data.

## 3. Host the game (pick one)
**GitHub Pages**
1. Create a new public repository on GitHub, e.g. `bio-dungeon`.
2. Upload `index.html` (Add file → Upload files → Commit).
3. Settings → **Pages** → Source: *Deploy from a branch* → `main` / root → Save.
4. After a minute your game is live at `https://<your-username>.github.io/bio-dungeon/`.

**Netlify**
1. Sign up free at https://app.netlify.com, then go to https://app.netlify.com/drop.
2. Drag the folder containing `index.html` onto the page. You get a link like `https://something.netlify.app`.

Optional: in Firebase → Authentication → Settings → **Authorized domains**, add your site's domain (e.g. `your-username.github.io`).

---

## Teacher passcode (stops students creating classes)
Teacher tools are hidden from the main page. Open them by adding **#teacher** to the link, e.g. `https://hk07-dot.github.io/bio-dungeon/#teacher`.
To create classes you need the teacher passcode. Set it once in Firebase → Realtime Database → **Data** tab: hover the top row → **+** → Key `teacherPasscode`, Value your passcode (keep the quotes so it's text) → Add. The passcode can't be read by students; the security rules only check it. To change it later, edit that value; each teacher device will ask for the new one.

## Running a class
**Teacher**
1. Open the game link with **#teacher** at the end → enter the passcode (first time on this device) → type a class name (e.g. `4 Sains 1`) → **Create class & get PIN**.
2. Put the dashboard on the projector. It shows the link, the big **Game PIN**, a live leaderboard, accuracy by topic, progress by job class, and a card for each student.
3. Use **🔒 Lock class** to stop new progress being saved (e.g. after a quiz period), and **🔓 Unlock** to reopen it. Tap **Remove** twice to delete a player, for example someone with an inappropriate nickname.
4. You can reuse the same class (same PIN) all term. Your classes are listed under **My classes**. Tap **🗑 Delete class** twice (on the dashboard or in My classes) to delete a class and all its students' progress.

**Students**
1. Open the same link → **🎮 Join with Game PIN** → enter the PIN and a nickname → pick a job class → play.
2. Progress saves on their device and syncs to the class automatically. They can view the leaderboard from the map.

## Good to know
- **Your teacher rights live in your browser.** The class belongs to the anonymous ID of the browser that created it. Manage classes from the same device and browser, and don't clear that browser's site data.
- **Students' progress is also tied to their browser.** If a student switches device, they start a new hero (they can rejoin with the same PIN).
- **Free plan limits** (Firebase Spark plan): about 100 students connected at the same time, 1 GB stored, 10 GB downloaded per month. That's plenty for several classes.
- **Points** on the leaderboard: 100 per correct answer + 500 per zone cleared.
- The page still works for **solo play** before Firebase is set up. Join/Host just shows a "not set up yet" note.
