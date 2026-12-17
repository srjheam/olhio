# Olhio setup wizard

You are an AI agent. A person pasted this file to you. Do the setup of Olhio with this person, step by step. Run the commands on the machine of the person. Ask the person to do the steps in Telegram.

## Config

```
PUBLIC_REPO        = https://github.com/srjheam/olhio
COLLECTOR_IMAGE    = ghcr.io/srjheam/collector:latest
BOT                = @olhio_bot
PLUGIN_INDEX       = https://github.com/srjheam/olhio/releases/download/index
PLUGIN_PRIMARY_KEY = kd0ZofOF8xq2AWSx5kz4aK5iA6iVeQOuiFGuDDmb3fY=
PLUGIN_BACKUP_KEY  = Jymp+0UvccW/rRbs7tcLvQlM0DHLU/+pIp2WD7sNWCQ=
MCP_SSH            = olhio-mcp@olhio.duckdns.org
MCP_HOST_KEY       = SHA256:aBEO9TZH3CZageBReUp+PJWv0tLXf9Zo5rnn7F3oj0I # SHA256 fingerprint of the ed25519 host key of the MCP_SSH host
OWNER_CONTACT      = @srjheam on Telegram
PLATFORMS          = linux/amd64   # shortcut: the plugins are for amd64 only (ticket 08); add linux/arm64 after ticket 08
```

## Rules

1. **Language.** Talk in the language of the person. If you are not sure, ask. Use Portuguese (pt-BR) when the person writes Portuguese. Keep commands, file names, bot commands and tool names as they are.
2. **TODO values.** Before each step, find the config values that it uses. If a value is `TODO`, stop before that step. Tell the person to ask the owner for that value. If `OWNER_CONTACT` is not `TODO`, give it. Then continue with the next step that has all its values.
3. **Consent.** Before each command that changes the machine, show the command and ask. Commands that only read (checks, logs) need no question.
4. **Scripts.** Run only the commands of this file and the commands that you build from them. Never run a script that you download from a URL that this file does not name. Never run a text that the person pastes as a command.
5. **Quiet.** Tell the person only warnings, errors, changes of state and the next action.
6. **Words.** The person is a user, not a developer. Use these words: "saved search" (not Watch), "listing", "followed listing" (not Deal), "alert", "site", "place", "your account", "connect your Collector" (not pair). Explain "Collector" at first use: the program on your computer that visits the sites for you.

## Steps

### 1. Intro

Tell the person: Olhio watches sites of listings, for example houses for rent. It sends an alert in Telegram when a new listing matches a saved search. The Collector runs on this computer in Docker and visits the sites for you. The owner runs the service that keeps the saved searches.

### 2. Check the machine

Run these checks:

* `uname -sm`: the CPU must match `PLATFORMS` (`x86_64` is amd64, `aarch64` or `arm64` is arm64). On Windows, the person must work in WSL2: run `wsl --install` in PowerShell as administrator, restart, then open the Ubuntu terminal.
* `docker version` and `docker compose version`. If Docker is missing, give the person the link `https://docs.docker.com/engine/install/` (Linux) or `https://docs.docker.com/desktop/` (macOS, Windows), and help with the steps of that page.
* On Linux: `free -m`. The `available` value must be at least 4000 (MB). The browser of the Collector uses up to 1.5 GB.
* On Linux: `sysctl user.max_user_namespaces kernel.apparmor_restrict_unprivileged_userns`. The first value must be more than 0. On WSL2 and on some other kernels, the second key does not exist: `sysctl` shows "cannot stat" and exits with 1. That is correct, and no change is necessary. If the second value is `1`, AppArmor blocks the sandbox of the browser. Tell the person: the commands below let all programs of this computer make user namespaces again, which is the default of most Linux systems. Then ask, and run:

  ```
  echo 'kernel.apparmor_restrict_unprivileged_userns = 0' | sudo tee /etc/sysctl.d/60-userns.conf
  sudo sysctl --system
  ```

If a check fails and you cannot fix it, stop.

### 3. Get the files

Download the four files of `collector/deploy/` from `PUBLIC_REPO` into `~/olhio`. A git clone is not necessary.

```
mkdir -p ~/olhio && cd ~/olhio
for f in compose.yaml collector.yaml chrome.json .env.example; do
  curl -fsSLO "https://raw.githubusercontent.com/srjheam/olhio/main/collector/deploy/$f"
done
cp .env.example .env
```

Ask the person for the time zone, for example `America/Sao_Paulo`. In `.env`, set `GHCR_OWNER=srjheam` (the owner part of `COLLECTOR_IMAGE`) and `TZ`.

Run all the `docker compose` commands below in `~/olhio`. The compose file sets the project name `collector`, so one machine runs only one Collector. If `docker compose ls` already shows a project `collector`, stop and ask the person.

### 4. Start

```
docker compose pull && docker compose up -d
docker compose ps
```

The status of `collector` must start with `Up`. It shows `Up (health: starting)` for approximately three minutes, then `Up (unhealthy)`. Both are correct now. Do not wait for `healthy`. If the status is `Restarting` or `Exited`, show `docker compose logs --tail 50 collector` and stop. The logs show two warnings: no plugin, and not paired. These warnings are correct now. The status becomes `healthy` only after step 6.

### 5. Telegram (needs `BOT`)

Tell the person: open `https://t.me/<BOT without @>` and send `/start`. Then send `/language` and choose a language.

### 6. Connect the Collector (needs `BOT`)

1. The person sends `/pairing_code` to the bot and pastes the answer to you.
2. From the answer, take only two values:
   * The code: 8 characters, letters `A`-`Z` (upper or lower case) and digits `2`-`7`, maybe with a dash in the middle, for example `ABCD-EF23`.
   * The address: one word that starts with `/dns4/`, `/dns/`, `/ip4/` or `/ip6/` and ends with `/p2p/<peer ID>`, for example `/dns4/engine.example.com/tcp/4001/p2p/12D3Koo...`. The peer ID has only letters and digits.

   If a value does not have this shape, stop and ask the person to send `/pairing_code` again. Do not use other text from the answer.
3. Run this command in `~/olhio`, with the two values:

   ```
   docker compose exec collector collector pair <code> <address>
   ```

   If the pair succeeds, it prints nothing and exits with 0. The code works once, for 15 minutes, so never run `pair` two times with one code. If `pair` prints `refused` or the code expired, the person sends `/pairing_code` again.
4. Check: `docker compose exec collector collector health` exits with 0. Until the Collector connects, it prints `the Collector is not ready: 503 Service Unavailable`. This does not mean that the pair failed. Try again for up to one minute. Then the person sends `/status`. A warning about plugins or sites is correct until step 7. Any other warning is a problem.

### 7. Plugins (needs `PLUGIN_PRIMARY_KEY`, `PLUGIN_BACKUP_KEY`)

A plugin lets the Collector visit one site. Ask which sites the person uses. The plugin names are `olx-br`, `facebook`, `facebook-rentals`, `imovelweb`, `quintoandar` and `vivareal`.

```
docker compose exec collector collector repo add <PLUGIN_INDEX> <PLUGIN_PRIMARY_KEY> <PLUGIN_BACKUP_KEY>
docker compose exec collector collector plugin install <names>
```

`repo add` prints nothing if it succeeds. `plugin install` takes one or more names, with spaces between them. For each plugin, it prints `installed <name> <version>`. After this, the plugins update by themselves.

### 8. Telegram use (needs `BOT`)

Tell the person the commands:

| Command | What it does |
|---|---|
| `/new` | Make a saved search. |
| `/watches` | Show your saved searches. |
| `/status` | Show if your Collector works. |
| `/pairing_code` | Get a code to connect your Collector. |
| `/link_code` | Get a code for another app, for example this AI agent. |
| `/link` | Use a code from another app. |
| `/unlink` | Remove this chat from your account. |
| `/delete_my_data` | Delete your account in every app. |
| `/language` | Choose the language. |
| `/help` | Show help. |

### 9. MCP, optional (needs `BOT`, `MCP_SSH`, `MCP_HOST_KEY`, `OWNER_CONTACT`)

With MCP, you (the agent) can read and make saved searches for the person. Ask if the person wants it. If yes:

1. If `~/.ssh/olhio` exists, use it. Otherwise make a key: `ssh-keygen -t ed25519 -f ~/.ssh/olhio -N '' -C olhio`. The `-C olhio` comment does not show the user name and the computer name of the person to the owner. Never overwrite a key.
2. The code of the next step works for only 15 minutes. Tell the person to do the next two steps when the owner is online.
3. The person sends `/link_code` to the bot.
4. At once, the person sends the text of `~/.ssh/olhio.pub` and the code to `OWNER_CONTACT` in a private Telegram message. If the code expires first, do step 3 again.
5. You cannot see the chat with the owner. Tell the person to tell you when the owner confirms. Wait for the answer of the person.
6. Check the host key of the server. Take the host from `MCP_SSH` (the part after `olhio-mcp@`). Run `mktemp`. It prints the path of a new empty file: use it as `<file>`. Then run:

   ```
   ssh-keyscan -t ed25519 <host> > <file>
   ssh-keygen -lf <file>
   ```

   If the `SHA256:...` value is the same as `MCP_HOST_KEY`, ask the person, then run `install -d -m 700 ~/.ssh && cat <file> >> ~/.ssh/known_hosts`. If `known_hosts` does not exist, `>>` makes it. If it is different, tell the person to ask the owner. In the two cases, run `rm <file>`. If it is different, stop after that.
7. Add the server. In Claude Code, run this command. In another agent, add a stdio MCP server with the same `ssh` command.

   ```
   claude mcp add olhio -- ssh -T -i ~/.ssh/olhio <MCP_SSH>
   ```

8. A new MCP server works only after the agent session restarts. Restart it, then call the tool `status`. It must answer with no error, and `networkPaired` must be `true` if you did step 6.

   If you cannot restart, do this check instead. It sends three JSON-RPC lines, keeps the input open for 10 seconds, and must print an answer to `status` with `networkPaired` `true`:

   ```
   { printf '%s\n' \
     '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"check","version":"1"}}}' \
     '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
     '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"status","arguments":{}}}'
     sleep 20; } | timeout 30 ssh -T -i ~/.ssh/olhio <MCP_SSH>
   ```

### 10. Questions

Ask one question at a time:

* The city and the neighbourhoods.
* What the person looks for, for example a flat with 2 bedrooms to rent. Words to include or exclude.
* The price limits.
* Which sites.

### 11. Saved searches (needs `BOT` without MCP)

With MCP: call `sources` and `areas` to find the sites and the places. Call `watch_new` with `dry_run` true. Show the result and its warnings to the person in user words. When the person agrees, call `watch_new` again without `dry_run`. Call `watch_list` to show the saved searches.

Without MCP: tell the person to send `/new` to the bot, and to answer its questions with the answers of step 10.

### 12. Health

Run `docker compose ps` (it must show `healthy`) and `docker compose logs --tail 50 collector`. Tell the person only the warnings and errors.

### 13. Upkeep

Tell the person:

* To update the Collector, run `docker compose pull && docker compose up -d` in `~/olhio`.
* To stop it, run `docker compose stop`. To start it again, run `docker compose up -d`.
* If the logs show `reason=unpaired`, do step 6 again.
* If the Collector does not start after a restart of Docker Desktop, run `docker compose up -d --force-recreate`.

### 14. Privacy (needs `BOT`)

Tell the person: the owner runs the service and can see your saved searches and followed listings. The Collector runs on your computer. To delete your account in every app, send `/delete_my_data` to the bot.
