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

**microcoach_v2** is separate. It's a standalone teacher-coaching app (AI-generated micro-coaching from classroom data) on its **own** Amplify backend. It does not share the core backend and is not part of the root yarn workspace.

**networking** is a shared local library, not an app. It holds the API clients, GraphQL models, and shared types used by central/host/play. `play` and `host_v2` compile it before they start (their `start` script runs `yarn --cwd ../networking build` first), so you rarely build it by hand — but if you change a file in `networking/`, you must rebuild it for the apps to pick the change up.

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

1. **Git for Windows** — https://git-scm.com/download/win. Accept the defaults; this also installs **Git Bash**.
   **Use Git Bash as your terminal for everything below**, not CMD or PowerShell. The repo's scripts assume a Unix-style shell.
2. Tell git to leave line endings alone (some files in the repo are intentionally CRLF):
   ```
   git config --global core.autocrlf false
   ```
3. **nvm-windows** — download `nvm-setup.exe` from https://github.com/coreybutler/nvm-windows/releases and run it. Then reopen Git Bash:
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

These are **gitignored secrets** — ask Drew for them and drop them in place exactly:

| File | Goes in |
|---|---|
| `aws-exports.js` | `networking/src/` |
| `aws-exports.js` | `play/src/` |
| `aws-exports.js` | `host_v2/src/` |
| `aws-exports.js` (microcoach's own) | `microcoach_v2/src/` |
| `.env.local` | `play/` and `host_v2/` (PostHog keys — optional, app runs without) |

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

All four are Create React App and default to port **3000**, so give each its own port. One terminal tab per app, with the right Node version active in each.

*Windows: run these in **Git Bash** — the `PORT=3000 yarn start` syntax below works there. In PowerShell or CMD it does not.*

```
# central_v2
cd central_v2 && PORT=3000 yarn start

# host_v2  (builds networking first — first run takes a minute)
cd host_v2 && PORT=3001 yarn start

# play     (builds networking first)
cd play && PORT=3002 yarn start

# microcoach_v2
cd microcoach_v2 && PORT=3003 yarn start
```

Then:
- central → http://localhost:3000
- host → http://localhost:3001
- play → http://localhost:3002
- microcoach_v2 → http://localhost:3003

### Smoke test the core loop
1. Open **play** at :3002 — you should get the join-code screen.
2. Open **host** at :3001, start a game, note the 4-digit code.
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
```
rm -rf central_v2/node_modules host_v2/node_modules play/node_modules networking/node_modules
cd righton-app && yarn install
```
(microcoach_v2/node_modules is legitimate — leave it.)

**Changes in `networking/` don't show up**
Rebuild it: `yarn --cwd networking build`, then restart the app.

**`Cannot find module './aws-exports'`**
Missing config file — see Step 3.

**Node version errors on install**
`nvm use` in that tab, confirm with `node -v` → v22.14.0.

**Port 3000 already in use**
Another app is running. Use a different `PORT=` or `lsof -ti:3000 | xargs kill`.
