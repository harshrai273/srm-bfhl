# SRM BFHL — Full Stack Challenge

REST API + Frontend for the SRM Full Stack Engineering Challenge.

## Setup

```bash
npm install
npm start
```

Server runs on `http://localhost:3000`

## API

**POST /bfhl**

```json
{
  "data": ["A->B", "A->C", "B->D", "X->Y", "Y->Z", "Z->X"]
}
```

## Identity Setup

Edit `src/server.js` and fill in your details at the top:

```js
const USER_ID        = "yourname_ddmmyyyy";
const EMAIL_ID       = "you@college.edu";
const ROLL_NUMBER    = "XXXXXXXXX";
```

## Deploy to Render

1. Push this repo to GitHub
2. Create a new **Web Service** on [render.com](https://render.com)
3. Build command: `npm install`
4. Start command: `npm start`

## Deploy to Vercel

Add a `vercel.json`:

```json
{
  "version": 2,
  "builds": [{ "src": "src/server.js", "use": "@vercel/node" }],
  "routes": [{ "src": "/(.*)", "dest": "src/server.js" }]
}
```

Then run `vercel --prod`.
