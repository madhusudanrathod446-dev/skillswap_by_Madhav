# SkillSwap

A peer learning marketplace where students earn time credits by teaching and spend them on sessions with other students.

[Open the live website](https://skillswap-studio-71.publiczebu2.chatgpt.site/)

## Run locally

Use Node.js 24 or newer. The compiled frontend is included.

```sh
npm start
```

Open [SkillSwap](http://127.0.0.1:3000). Swipe up or click the welcome prompt. Guest access is available immediately. Optional local profiles use a username and password. The hosted website uses ChatGPT sign-in and separate storage.

## Project

- React source, the support classifier and booking rules are in `src/`.
- The Node.js server in `server.mjs` creates `data/skillswap.sqlite` automatically. Back up this folder before replacing the project. Keep it out of Git.
- Guest demo members share one local demo. Use fictional data and sample notes only.
- Run `npm test` to test booking, credits, cancellations and ratings.
- To edit and rebuild the frontend, run `npm install` and then `npm run build`.

See [the setup notes](README.txt) for storage, backups and profile details.
