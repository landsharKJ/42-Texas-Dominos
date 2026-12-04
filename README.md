# 42 with friends (Texas 42 and Shoot the Moon)

A private browser table for up to 4 players; bots fill empty seats. The host picks the game in the lobby: **Texas 42** or **Shoot the Moon**.

## Deploy on Render
1. Upload every file in this folder to the ROOT of your GitHub repository (index.html must sit next to server.js).
2. In Render: Manual Deploy, then "Deploy latest commit". Keep the TABLE_PASSWORD environment variable.
3. Open the site and hard refresh. The footer shows "Build 1.3.0".

Visit `/healthz` to see the build, the phase and the current game.

## Changing the code
Edit `engine.js` (rules and bots), `app.js`, `style.css` or `template.html`, then run `python3 build.py` to regenerate `index.html`, which is the file the server sends.

## Tests
`node tests/moon_unit.js` plays full Moon games with bots and checks the scoring.
`node tests/smoke_moon_server.js` needs the server running (`PORT=3917 TABLE_PASSWORD=x BOT_DELAY_SCALE=0.02 node server.js`).

## Shoot the Moon rules as built
4 players in partnerships, all 28 dominoes, 7 each. Same suits, following and trump as 42, but no count dominoes: every trick is 1 point. Each seat bids once: 4, 5, 6 or 7 tricks, or Shoot the moon (all 7, worth 21). The high bidder names trump (0 to 6, doubles, or no trump) and leads. Bidders who take at least their bid score the tricks they won; otherwise they lose the bid (or 21). The other team always scores its tricks. First to 21 (host can pick 11 or 31); if both cross on one hand, the bidders win. All 7 tricks are always played.
