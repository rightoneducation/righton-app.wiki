# Local Setup — Zero to Running

Goal: from a blank laptop to `central_v2`, `host_v2`, `play`, and `microcoach_v2` running on localhost.

---

## Part 1 — What the apps are

**The three core RightOn apps** share one AWS backend (AppSync/GraphQL + DynamoDB + Cognito):

| App | Who uses it | What it does |
|---|---|---|
| **central_v2** | Teachers | Library of games and questions. Browse, search, create/edit games, then launch one — which hands off to Host. |
| **host_v2** | Teacher, in class | Runs the live game. Teacher-facing dashboard: shows the join code, advances phases, displays student answers and discussion. |
| **play** | Students, on phones | Student game client. Join by code, answer questions, see results. |

Flow: teacher finds a game in **central** → launches it → **host** creates a GameSession with a 4-digit code → students join in **play** → host and play stay in sync over GraphQL subscriptions.

**networking** is a shared local library. It holds the API clients, GraphQL models, and shared types used by central/host/play. `play` and `host_v2` compile it before they start (their `start` script runs `yarn --cwd ../networking build` first), so you rarely build it by hand — but if you change a file in `networking/`, you must rebuild it for the apps to pick the change up.

**microcoach_v2** is separate. It's a standalone teacher-coaching app (AI-generated micro-coaching from classroom data) on its **own** Amplify backend. It does not share the core backend and is not part of the root yarn workspace.

---

## Part 2 — Prerequisites (once per laptop)

Do the section for your OS, then continue to Part 3. Everything after Part 2 is identical on both.

### macOS

1. **Homebrew** — paste the install command from https://brew.sh into the terminal. When it finishes it prints two `echo ... >> ~/.zprofile` lines — run them, then reopen the terminal.
   (It may pull in Apple's Command Line Tools, ~1GB. That's just the compilers, not the full Xcode app.)
2. **Git**:
   ```
   brew install git
   git --version
   ```
3. **nvm** (Node version manager):
   ```
   brew install nvm
   ```
   Then run `brew info nvm` and add the two lines it shows to your `~/.zshrc`. Reopen the terminal and confirm `nvm --version` prints something.
4. **Node 22.14.0** (the version pinned in `.nvmrc`):
   ```
   nvm install 22.14.0
   nvm alias default 22.14.0
   node -v          # must print v22.14.0
   ```
5. **Yarn 1.22.22** (Yarn Classic — *not* Yarn 2+):
   ```
   npm install -g yarn@1.22.22
   yarn --version   # must print 1.22.22
   ```

### Windows

1. **Git for Windows** — https://git-scm.com/download/win. Accept the defaults.
2. Tell git to leave line endings alone (some files in the repo are intentionally CRLF):
   ```
   git config --global core.autocrlf false
   ```
3. **nvm-windows** — download `nvm-setup.exe` from https://github.com/coreybutler/nvm-windows/releases and run it. Then reopen your terminal:
   ```
   nvm install 22.14.0
   nvm use 22.14.0
   node -v          # must print v22.14.0
   ```
   Note: nvm-windows does **not** read `.nvmrc`, so pass the version explicitly (`nvm use 22.14.0`) wherever this guide says `nvm use`.
4. **Yarn 1.22.22** (Yarn Classic — *not* Yarn 2+):
   ```
   npm install -g yarn@1.22.22
   yarn --version   # must print 1.22.22
   ```
5. Clone the repo (Part 3) to a **short path on C:** such as `C:\dev\righton-app`. Deep paths hit the Windows 260-character path limit during `yarn install`.

### Both

Ask Drew for: a GitHub invite to `rightoneducation`, and the config files listed in Step 3 below.

---

## Part 3 — Clone and install

### Step 1 — Clone
```
git clone https://github.com/rightoneducation/righton-app.git
cd righton-app
git checkout dev
```
`dev` is the main working branch. Branch off `dev` for all work.

### Step 2 — Use the right Node version
```
nvm use
```
(reads `.nvmrc` → 22.14.0). Do this in every new terminal tab.

### Step 3 — Get the config files

These are **gitignored, generated files** — ask Drew for the `righton-config.zip`. It mirrors the repo's folder structure, so you can drag its folders onto your clone and choose Merge:

| File | Goes in |
|---|---|
| `aws-exports.js` | `networking/src/` |
| `aws-exports.js` (microcoach's own) | `microcoach_v2/src/` |
| `aws-exports.js` (microcoach's own) | `microcoach_v2/src/api/` |
| `.env.local` | `play/` and `host_v2/` (PostHog keys — optional, apps run without) |

`central_v2`, `host_v2` and `play` don't need their own `aws-exports.js` — all three read backend config through the shared `networking` package, so `networking/src/aws-exports.js` covers them. `microcoach_v2` is on its own backend and needs both of its files (they differ — don't swap them).

`networking/src/aws-exports.example.js` shows the shape of the file.

### Step 4 — Install the workspace (central_v2, host_v2, play, networking)

**Run this from the repo root. Never run `yarn install` inside an app folder** — it creates a duplicate copy of React and everything breaks in confusing ways. A `postinstall` check will fail the build if you do.

```
cd righton-app
yarn install
```

### Step 5 — Install microcoach_v2 (separate package)

microcoach_v2 is *not* in the workspace, so it installs on its own:
```
cd microcoach_v2
yarn install
cd ..
```

---

## Part 4 — Run them

One terminal tab per app, with the right Node version active in each (`nvm use`, or `nvm use 22.14.0` on Windows):

```
cd central_v2
yarn start
```
...and the same in its own tab for `host_v2`, `play`, and `microcoach_v2`. (`host_v2` and `play` build networking first, so their first run takes an extra minute.)

All four default to port 3000. The first one takes it; each one after that asks *"Something is already running on port 3000. Would you like to run the app on another port instead?"* — press **Y**. It picks the next free port and prints the URL. So in the order above you'll get :3000, :3001, :3002, :3003.

### Smoke test the core loop
1. Open **play** — you should get the join-code screen.
2. Open **host**, start a game, note the 4-digit code.
3. Enter that code in play, join with a name, and confirm the team shows up on host.

(Central launching a game points at the deployed host, not your localhost — so test the host/play loop directly as above.)

---

## Part 5 — Everyday commands

```
yarn lint                      # inside any app folder
yarn --cwd networking build    # after editing anything in networking/
yarn verify                    # from root: checks install location + dep consistency
```

---

## Troubleshooting

**`Invalid hook call` / two-React errors, or weird MUI crashes**
You ran `yarn install` inside an app folder. Fix:
Delete the `node_modules` folder inside `central_v2`, `host_v2`, `play`, and `networking` (Finder/Explorer is fine), then re-run `yarn install` from the repo root.
Leave `microcoach_v2/node_modules` alone — that one belongs there.

**Changes in `networking/` don't show up**
Rebuild it: `yarn --cwd networking build`, then restart the app.

**`Cannot find module './aws-exports'`**
Missing config file — see Step 3.

**Node version errors on install**
`nvm use` in that tab, confirm with `node -v` → v22.14.0.

**An app won't free its port after you stop it**
Run `npx kill-port 3000`.
