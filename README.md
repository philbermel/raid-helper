# Raid planner

Route planner, roster, composition, BiS lists, loot council and logs for WoW: Forever phase 1.

## Put it online with GitHub Pages

1. Create a repository on GitHub and upload `index.html`, `guild-data.js`, `README.md` and the `maps` folder.
2. Open **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`. Save.
4. Wait for the link to appear on that page.

## Where data is saved

The page starts with the guild's own data from `guild-data.js`: roster, raid groups, BiS lists, loot and routes. Replace that file to update it.

Everything you enter stays in the browser you entered it in. Nothing is sent to GitHub. To move a guild between people or computers, use **Copy guild code** and **Load guild code** on the Roster tab.

## Data sources

- DPS lists: physixtential/forever-raid-bis, simulated with WoWSims Forever
- Tank and healer lists: wowtbc.gg
- Items and drops: wowsims/forever (MIT)

Maps are by Santiago Reyes (https://sreyesmaps.com/) and are his work. World of Warcraft names belong to Blizzard Entertainment.
