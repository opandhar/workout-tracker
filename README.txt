WORKOUT TRACKER — put it on your phone (about 5 minutes, free)

1. Make a free GitHub account at github.com (skip if you have one).
2. Click "+" (top right) → "New repository". Name it workout-tracker, set it to Public, click "Create repository".
3. On the new page, click "uploading an existing file". Drag in ALL the files from this folder
   (index.html, manifest.webmanifest, sw.js, xlsx.full.min.js, and the three icon PNGs). Click "Commit changes".
4. Go to Settings → Pages. Under "Branch", choose "main" and "/ (root)", then Save.
   After a minute the page shows your link: https://YOUR-NAME.github.io/workout-tracker/
5. On your phone, open that link:
   - Android (Chrome): tap ⋮ → "Install app" (or "Add to Home screen").
   - iPhone (Safari): tap Share → "Add to Home Screen".
   It opens full-screen from its own icon, works offline, and never asks you to log in.

YOUR DATA
- Everything is saved on your phone only. Nothing is sent anywhere.
- Setup → "Export to Excel" downloads a spreadsheet of every lift, run, ruck, test, body entry and goal.
- Setup → "Download backup file" saves a .json file; "Restore from backup" loads it on a new phone.
- Clearing your browser's site data for the app erases the log, so download a backup now and then.

UPDATING THE APP LATER
Upload a new index.html to the same repository. The installed app picks it up the next time it opens online.
If it doesn't, change CACHE='workouttracker-v3' in sw.js to workouttracker-v4 and upload sw.js too.
