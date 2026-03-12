# Neyther - Gaming & Proxy Hub

A gaming and proxy hub built for Vercel deployment. Features the Ultraviolet proxy, multiple games, tab cloaking, panic button, and about:blank mode.

---

## 🚀 Deploy to Vercel

1. Extract this ZIP
2. Go to [vercel.com](https://vercel.com) → New Project → drag the folder in
3. Click Deploy — no build step needed (static site)

---

## 🎮 Adding More Games

1. Drop your `.html` game file into the `games/` folder
2. Open `index.html` and find the `GAMES` array near the bottom:

```js
const GAMES = [
  { id: 'my-game', title: 'My Game', file: 'games/my-game.html', emoji: '🎯', tags: ['action'] },
  // add more here...
];
```

3. Add a new entry to the array and redeploy.

---

## 🔧 Ultraviolet Proxy Setup

This project uses [Ultraviolet](https://github.com/titaniumnetwork-dev/Ultraviolet).

The `uv/` folder needs the actual Ultraviolet JS bundles. Get them by running:

```bash
npm install @titaniumnetwork-dev/ultraviolet
```

Then copy from `node_modules/@titaniumnetwork-dev/ultraviolet/dist/` into your `uv/` folder:
- `uv.bundle.js`
- `uv.handler.js`
- `uv.sw.js`

You also need a **Bare server** (handles the actual proxied requests). Deploy one from:
👉 https://github.com/tomphttp/bare-server-node

Set `bare: '/bare/'` in `uv/uv.config.js` to point to it.

---

## ⚙️ Features

| Feature | How to use |
|---------|-----------|
| **Proxy** | Home page → type URL or search → Enter |
| **Games** | Games tab → click any game card |
| **Tab Cloaking** | Settings → Tab Cloaking → set title + icon |
| **About:Blank** | Settings → click "Open" |
| **Panic Button** | Settings → Record Key → press that key to close tab |
| **Sidebar panic** | Click the ✕ button in the sidebar |

---

## 📁 File Structure

```
neyther/
├── index.html          ← Main app
├── vercel.json         ← Vercel routing config
├── games/
│   ├── games.json      ← Game registry
│   ├── minecraft.html
│   ├── drive-mad.html
│   ├── hollow-knight.html
│   ├── ragdoll-hit.html
│   ├── retro-bowl.html
│   └── snow-rider.html
└── uv/
    ├── uv.config.js    ← UV configuration
    ├── sw.js           ← Service worker
    ├── uv.bundle.js    ← (install from npm)
    ├── uv.handler.js   ← (install from npm)
    └── uv.sw.js        ← (install from npm)
```
