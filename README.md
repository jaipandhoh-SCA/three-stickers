# Three Stickers

A dot-voting game about the University of Oregon's proposed budget cuts. Each visitor gets three stickers, places them on the things they would save, and then sees the live results. Each note flips over to show a summary from the AMAC Final Report (Nov. 30, 2026).

The page is a single file, `index.html`, served by GitHub Pages. Votes are stored in a Firebase Realtime Database.

## Connect the database

1. Go to https://console.firebase.google.com and create a project (Analytics can stay off).
2. In the left menu open **Build > Realtime Database**, press **Create Database**, pick a location, and start in **locked mode**.
3. Open the **Rules** tab, replace everything with the contents of `database.rules.json`, and press **Publish**.
4. Copy the database URL shown at the top of the **Data** tab. It looks like `https://your-project-default-rtdb.firebaseio.com`.
5. In `index.html`, set `DB_URL` to that URL. It is currently `https://three-stickers-default-rtdb.firebaseio.com`.

If `DB_URL` is not a Firebase address the page runs in preview mode: it works, but votes stay on each visitor's own device.

## Good to know

- Visitors can drag their own stickers (white centre) to another note at any time; the totals follow. Moving needs the current `database.rules.json` published in Firebase.
- "Vote once" is remembered per browser. There is no sign-in, so someone determined could vote again from another browser or device.
- To clear all votes, delete the `tally` and `dots` nodes in the Firebase console's Data tab.
- To read the totals, look at `tally/counts` and `tally/voters` in the Data tab.
