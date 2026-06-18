# Discord Verification Bot

A production-ready Discord.js v14 verification bot for Node.js 22. New members are
held in an **Unverified** role and locked out of the server until they solve an
image captcha. Behind the scenes, every account is run through an alt-detection
risk score, and high-risk accounts are held back for staff review instead of
being auto-approved.

## Features

- **Image captcha verification** — randomly generated text rendered to a PNG with
  noise/distortion, solved via a Discord modal.
- **Configurable attempts, timeout, and lockout** — fully tunable from `config.json`
  or live with `/verifyconfig`.
- **Alt-account risk scoring** — account age, default avatar, suspicious username
  patterns, and join-speed heuristics combine into a 0–100 score and a
  Low/Medium/High risk level.
- **High-risk holdback** — accounts that pass the captcha but score High risk stay
  Unverified and trigger a staff alert with a full report, instead of being
  auto-approved.
- **Channel lockdown** — the Unverified role is automatically denied access to
  every channel except the verification channel.
- **Full audit log** — joins, verification successes/failures, suspicious
  accounts, and every staff action are logged to a Discord channel as embeds.
- **Staff tooling** — `/setupverify`, `/verifyconfig`, `/forceverify`, `/unverify`,
  `/riskcheck`.
- **Security by design** — ephemeral-only captcha flow, session keyed by the
  authenticated Discord user ID, per-user cooldowns, lockouts after repeated
  failures, and staff-only command gating.

## Folder Structure

```
discord-verification-bot/
├── package.json
├── config.json                  # All IDs and tunables (tracked in git)
├── .env.example                 # Secrets template (copy to .env, NOT tracked)
├── .gitignore
├── deploy-commands.js            # Registers slash commands with Discord
├── README.md
└── src/
    ├── index.js                  # Entry point
    ├── config/
    │   └── config.js             # Loads/saves config.json
    ├── commands/
    │   ├── setupverify.js
    │   ├── verifyconfig.js
    │   ├── forceverify.js
    │   ├── unverify.js
    │   └── riskcheck.js
    ├── events/
    │   ├── ready.js
    │   ├── guildMemberAdd.js
    │   └── interactionCreate.js
    ├── handlers/
    │   ├── commandHandler.js     # Loads commands into a Collection
    │   ├── eventHandler.js       # Binds events to the client
    │   ├── buttonHandler.js      # Verify / Enter Code button logic
    │   └── modalHandler.js       # Captcha modal submit logic
    └── utils/
        ├── captcha.js            # Captcha text + image generation
        ├── riskAnalyzer.js       # Alt-detection scoring
        ├── sessionManager.js     # In-memory captcha sessions + lockouts
        ├── cooldownManager.js    # Generic per-user cooldowns
        ├── permissions.js        # Staff permission checks
        ├── embeds.js             # Branded embed builders
        ├── logger.js             # Logging to console + log channel
        └── channelLockdown.js    # Unverified channel permission lockdown
```

## Prerequisites

- **Node.js 22+**
- A Discord application + bot — create one at the
  [Discord Developer Portal](https://discord.com/developers/applications)
- Three roles already created in your server: **Unverified**, **Member**, **Staff**
  (named however you like — only the IDs matter)
- A text channel for verification, and a text channel for logs (can be the same
  channel, or split log/staff-alert channels)

## Discord Developer Portal Setup

1. Create a New Application → add a **Bot** under the Bot tab.
2. Copy the **Bot Token** — you'll need it for `.env`.
3. Under **Bot → Privileged Gateway Intents**, enable **SERVER MEMBERS INTENT**.
   This is required for the bot to detect joins (`guildMemberAdd`) and read
   account creation dates — the bot will not start correctly without it.
4. Under **OAuth2 → URL Generator**, select the `bot` and `applications.commands`
   scopes, and these bot permissions:
   - Manage Roles
   - View Channels
   - Manage Channels *(needed for the optional channel lockdown)*
   - Send Messages
   - Embed Links
   - Attach Files
   - Read Message History
5. Use the generated URL to invite the bot to your server.
6. **Role hierarchy matters:** drag the bot's role above the Unverified and
   Member roles in Server Settings → Roles, or role assignment will fail.

## Installation

```bash
git clone <this project>
cd discord-verification-bot
npm install
```

### node-canvas native dependency

The captcha image generator uses [`node-canvas`](https://github.com/Automattic/node-canvas),
which compiles native bindings against Cairo. If `npm install` fails on the
`canvas` package, install the system libraries first:

**Ubuntu / Debian:**
```bash
sudo apt-get update
sudo apt-get install -y build-essential libcairo2-dev libpango1.0-dev libjpeg-dev libgif-dev librsvg2-dev
```

**macOS (Homebrew):**
```bash
brew install pkg-config cairo pango libpng jpeg giflib librsvg
```

**Windows:** native builds are unreliable on Windows directly — use
[WSL](https://learn.microsoft.com/en-us/windows/wsl/install) with the Ubuntu
instructions above, or follow the
[node-canvas Windows guide](https://github.com/Automattic/node-canvas/wiki/Installation:-Windows).

> This sandbox could not run `npm install` (no network access), so dependencies
> have not been installed or executed here. Run `npm install` yourself and do a
> local test run before deploying to production.

## Configuration

### 1. Environment variables (secrets)

```bash
cp .env.example .env
```

Fill in `.env`:

| Variable | Description |
|---|---|
| `DISCORD_TOKEN` | Your bot's token from the Developer Portal |
| `CLIENT_ID` | Your application's Client ID (Developer Portal → General Information) |

### 2. config.json (IDs and behavior)

Edit `config.json` directly, or use `/verifyconfig set` once the bot is running.

| Field | Description |
|---|---|
| `guildId` | Your server's ID |
| `channels.verifyChannelId` | Channel where `/setupverify` posts by default |
| `channels.logChannelId` | Channel where all logs (joins, verifications, suspicious accounts, staff actions) are posted |
| `channels.staffAlertChannelId` | Channel pinged for High-risk holdbacks (falls back to `logChannelId` if blank) |
| `roles.unverifiedRoleId` | Role assigned on join, removed on success |
| `roles.memberRoleId` | Role granted after successful verification |
| `roles.staffRoleId` | Role allowed to run staff commands (Administrator also always works) |
| `branding.serverName` | Name shown in the verify embed title |
| `branding.embedColor` | Hex color used across embeds |
| `branding.logoUrl` | Thumbnail image URL for the verify embed |
| `branding.footerText` | Footer text on every embed |
| `captcha.length` | Number of characters in the captcha |
| `captcha.maxAttempts` | Failed attempts allowed before lockout |
| `captcha.timeoutSeconds` | How long a captcha session stays valid |
| `captcha.lockoutMinutes` | Lockout duration after max attempts are exhausted |
| `alt.recentAccountThresholdDays` | Age window for the "recently created" check |
| `alt.riskThresholds.medium` / `.high` | Score cutoffs for risk levels |

### Getting IDs

Enable Developer Mode in Discord (User Settings → Advanced → Developer Mode),
then right-click any server, channel, or role and choose **Copy ID**.

## Deploying Slash Commands

Commands are registered guild-scoped (near-instant updates, vs. up to an hour
for global commands):

```bash
npm run deploy
```

Re-run this any time you add, remove, or change a command's options.

## Running the Bot

```bash
npm start          # production
npm run dev         # auto-restarts on file changes (node --watch)
```

### Long-running deployment

**Option A — pm2:**
```bash
npm install -g pm2
pm2 start src/index.js --name discord-verify-bot
pm2 save
pm2 startup     # generates the OS-specific boot script
```

**Option B — systemd (Linux):** create `/etc/systemd/system/discord-verify-bot.service`:
```ini
[Unit]
Description=Discord Verification Bot
After=network.target

[Service]
Type=simple
WorkingDirectory=/path/to/discord-verification-bot
ExecStart=/usr/bin/node src/index.js
Restart=on-failure
EnvironmentFile=/path/to/discord-verification-bot/.env

[Install]
WantedBy=multi-user.target
```
Then: `sudo systemctl enable --now discord-verify-bot`

**Option C — Docker:**
```dockerfile
FROM node:22-bookworm-slim
RUN apt-get update && apt-get install -y build-essential libcairo2-dev libpango1.0-dev libjpeg-dev libgif-dev librsvg2-dev && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev
COPY . .
CMD ["node", "src/index.js"]
```

## Command Reference

| Command | Description | Permission |
|---|---|---|
| `/setupverify [channel] [lockdown]` | Posts the verify embed + button; optionally locks down all other channels for Unverified | Manage Guild |
| `/verifyconfig view` | Shows the current configuration | Manage Guild |
| `/verifyconfig set <field> <value>` | Updates a config field and saves it to disk | Manage Guild |
| `/forceverify <user> [reason]` | Manually verifies a member, bypassing captcha and risk check | Moderate Members |
| `/unverify <user> [reason]` | Reverts a member back to Unverified | Moderate Members |
| `/riskcheck <user>` | Runs the alt-detection report against any member on demand | Moderate Members |

Staff with the **Administrator** permission can always use these commands
regardless of the configured Staff role.

## How Verification Works

1. New member joins → assigned **Unverified**, join is logged, an immediate
   risk check runs (High-risk accounts are flagged at join already, before
   they've even attempted verification).
2. Member clicks **Verify** on the embed posted by `/setupverify`.
3. Bot generates a captcha image and replies **ephemerally** (only the
   clicking user can see it) with the image and an **Enter Code** button.
4. Clicking **Enter Code** opens a modal with a single text field.
5. On submit:
   - **Wrong answer** → attempt is logged, attempts incremented; if attempts
     remain, a new captcha is generated; if exhausted, the user is locked out
     for `captcha.lockoutMinutes`.
   - **Correct answer** → a fresh risk check runs:
     - **Low/Medium risk** → Unverified removed, Member added, success logged,
       welcome message shown.
     - **High risk** → user stays Unverified, a detailed report is posted to
       the staff alert channel, and the user is told their verification is
       pending manual review (use `/forceverify` to clear them, or
       kick/ban directly).

## Customization Guide

- **Captcha difficulty/timing:** `config.captcha.*`, editable live via
  `/verifyconfig set`.
- **Embed branding:** `config.branding.*` — color, logo, footer, server name.
- **Risk scoring weights:** edit the point values and regex patterns directly
  in `src/utils/riskAnalyzer.js`; thresholds for Medium/High live in
  `config.alt.riskThresholds`.
- **Captcha image style:** tweak canvas drawing logic (noise lines, colors,
  font, distortion) in `src/utils/captcha.js`.
- **Verify embed copy:** edit `buildVerifyEmbed()` in `src/utils/embeds.js`.

## Security Notes

- The captcha image and modal are only ever sent **ephemerally**, so only the
  clicking user can ever see or interact with their own challenge — this is
  enforced by Discord itself, not just convention, preventing spoofing.
- Captcha sessions and lockouts are keyed by the **authenticated Discord user
  ID** from the interaction, not anything client-supplied.
- A short cooldown on the Verify button prevents rapid-fire image generation
  spam from a single user.
- Repeated failures trigger a timed lockout independent of the cooldown.
- All staff commands check for the configured Staff role or Administrator
  permission, and also set Discord's native `setDefaultMemberPermissions` as
  a baseline so they don't even appear in the command list for non-staff by
  default.

## Troubleshooting

| Symptom | Likely Cause |
|---|---|
| `canvas` fails to install | Missing system libraries — see the node-canvas section above |
| Bot never assigns Unverified on join | SERVER MEMBERS INTENT not enabled in the Developer Portal |
| Role assignment errors in logs | Bot's role is positioned below Unverified/Member in Server Settings → Roles |
| Slash commands don't show up | Forgot to run `npm run deploy`, or `CLIENT_ID`/`guildId` are wrong |
| Captcha image fails to send | Bot missing Attach Files / Embed Links permission in that channel |
| Channel lockdown doesn't apply | Bot missing Manage Channels permission, or role positioned too low |

## License

MIT
