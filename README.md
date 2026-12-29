# Doomsday Daily bot

Posts a Magic: The Gathering Doomsday puzzle in your Discord server every day, and checks and scores the piles people send.

This is a copy of the bot from [doomsday-bot](https://github.com/LiamFallon213/doomsday-bot), which also has the website, the tests and the research. Change things there, then copy them here with `tools/export_bot.py`, so the bot and the website keep the same rules.

## Commands

| Command | Who | What it does |
|---|---|---|
| `/pile card1 … card5 line` | Anyone | Your pile, top card first. `line` (how it wins) is optional. Each card option autocompletes from the Dimir Doomsday list, offering only cards still left after the board and your other picks (sideboard cards only post-board) |
| `/dd today` | Anyone | Shows the current puzzle |
| `/dd leaderboard` | Anyone | This week's race or all-time points |
| `/dd points [member]` | Anyone | Someone's weekly and all-time points |
| `/dd rules <pile>` | Anyone | Every step of the rules engine's check (advice only) |
| `/dd card <name>` | Anyone | A card's picture and rules text, from Scryfall |
| `/dd check [card1 … card5]` | Anyone | Doomfish in Discord. Opens a private form where you set up any board, then checks your pile or finds the best one. The result is posted for everyone, behind spoilers |
| `/dd checks [member]` | Admin | Who used `/dd check`. ⚠️ marks a check on a day's puzzle, and 🚨 means they then sent the pile they checked or were shown |
| `/dd setup <channel> [admin_role] [ping_role]` | Admin | Picks the puzzle channel, an optional admin role, and an optional role to ping when each day's puzzle goes up. Running it again replaces all three |
| `/dd post_now` | Admin | Posts today's puzzle right away |
| `/dd repost [ping]` | Admin | Posts the current puzzle's message again and removes the old one. The puzzle, thread, piles and points stay the same |
| `/dd rule <pile> <verdict>` | Admin | Accept, reject or reopen a pile |
| `/dd pending` | Admin | Lists piles that need a moderator: ones the check couldn't decide, and appeals |
| `/dd queue` | Admin | Shows the Claude boards waiting for the coming days, with Doomfish's best score for each (no piles) |
| `/dd batch` | Admin | Has Claude write a batch of boards now (default 10), for a new card or a bad batch |
| `/dd practice [number] [card1 … card5]` | Anyone | Lists the 14 test puzzles, shows one privately, or checks a pile against it (posted for everyone, behind spoilers). Never the daily board, and no points |

"Admin" means anyone with **Manage Server**, plus the role from `/dd setup` or `ADMIN_ROLE_ID`.

## Setup

### 1. Create the Discord bot

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications) and press **New Application**. Name it (for example "Doomsday Daily").
2. Open the **Bot** tab and press **Reset Token**. Copy the token into your `.env` as `DISCORD_TOKEN`. Treat it like a password: never post it or commit it.
3. Still on the Bot tab, you can leave all three **Privileged Gateway Intents** off. The bot uses slash commands, forms and buttons, so it doesn't need Message Content or Server Members.
4. Copy the **Application ID** from the **General Information** tab.

### 2. Invite it to your server

The bot prints its invite link in the log the first time it starts. Or build it yourself, replacing `APP_ID`:

```
https://discord.com/oauth2/authorize?client_id=APP_ID&scope=bot+applications.commands&permissions=309237730304
```

That permission number covers: View Channels, Send Messages, Embed Links, Read Message History, Create Public Threads and Send Messages in Threads.

### 3. Optional: an Anthropic API key

Without a key, the bot uses its built-in board generator. Everything else works, including the rules check of every pile.

For Claude features, sign in at the [Claude Console](https://platform.claude.com/), create an API key under **API Keys**, add a little credit, and put the key in `.env` as `ANTHROPIC_API_KEY`. A server needs a key, since nobody is there to sign in.

### 4. Run it

Needs [Python](https://www.python.org/downloads/) 3.10 or newer. On Windows, double-click `run_bot.bat`. On a Mac or Linux, run `./run_bot.sh`. The first time, it installs what the bot needs and makes a `.env` file for your token. After that it checks everything, starts the bot, and starts it again if it crashes. The bot is only online while that window is open.

Or do it by hand:

```bash
cd doomsday-bot
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env               # then fill in DISCORD_TOKEN (and the API key if you want)
python -m doomsday_bot --check     # tests the settings, database, today's board and your token. Posts nothing
python -m doomsday_bot
```

Put your server's id in `GUILD_IDS` so slash commands appear right away (right-click the server icon > Copy Server ID, with Developer Mode on in Discord's settings). Without it, global commands can take up to an hour to show.

In Discord, run `/dd setup #your-channel`, then `/dd post_now` to post the first puzzle. `/dd setup` tells you if the bot is missing a permission in that channel. If you pick a moderator role or a role to ping, turn on **Allow anyone to @mention this role** in its settings, or its pings won't notify anyone.

## Launch checklist

1. `python -m doomsday_bot --check` ends with "Ready to launch."
2. `/dd setup #channel @moderators @puzzles` in your server says where the puzzles will go.
3. `/dd post_now` posts the board and opens its thread.
4. Send a pile with `/pile`. It should show up in the thread, spoilered, with a verdict.
5. Tap **Appeal** on it, and check that a moderator gets the ping.
6. Restart the bot, and check that the buttons on that pile still work.

The bot copies its database to `backups/` every day and keeps the last seven. To go back to one, stop the bot and copy it over `doomsday.db` (delete `doomsday.db-wal` and `doomsday.db-shm` if they're there).

## Hosting and cost

The bot is one small Python process using about 150 MB of memory at its busiest, so give it 256 MB. Any of these work:

- **Free:** your own always-on PC or a Raspberry Pi; or a free-tier cloud VM such as Oracle Cloud's Always Free tier.
- **About $4 to $6 a month:** a small VPS from a provider like Hetzner or DigitalOcean. Check their current prices.

On a host that deploys from GitHub, the install command is `pip install -r requirements.txt` and the start command is `python main.py`. It needs no port or domain. Put `DISCORD_TOKEN` and `GUILD_IDS` in the host's environment variables. Give it storage that survives a redeploy and point `DB_PATH` at a file there (for example `/data/doomsday.db`), or every update wipes the points.

To keep it running on a Linux VPS, a systemd service works well. Save this as `/etc/systemd/system/doomsday-bot.service` (adjust the user and paths):

```ini
[Unit]
Description=Doomsday Daily Discord bot
After=network-online.target

[Service]
User=doomsday
WorkingDirectory=/home/doomsday/doomsday-bot
ExecStart=/home/doomsday/doomsday-bot/.venv/bin/python -m doomsday_bot
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Then `sudo systemctl enable --now doomsday-bot` and follow the log with `journalctl -u doomsday-bot -f`.
