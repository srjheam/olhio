# Run a Collector

This tutorial starts a Collector on a Linux machine and pairs it with an Engine. It takes about 20 minutes. When it ends, your Watches (the bot says "saved searches") run through your Collector.

## Requirements

* One of these machines, on amd64:
  * A VPS with 2 GB of RAM, 1 vCPU and 10 GB of disk.
  * A Windows laptop with 8 GB of RAM that runs WSL2. Windows: install WSL first. Open PowerShell as administrator, run `wsl --install`, restart, and open the Ubuntu terminal. Do all steps below in that terminal.
* [Docker Engine](https://docs.docker.com/engine/install/) with the Compose plugin. Run `docker compose version` to check it. On a machine with no Docker, run these two lines, then log out and log in again:

  ```
  curl -fsSL https://get.docker.com | sudo sh
  sudo usermod -aG docker "$USER"
  ```

* `git`.
* Internet access from the machine. The Collector connects out to the Engine. It needs no open port.
* Unprivileged "user namespaces". Chromium needs them for its sandbox. See [the check below](#check-the-namespaces).
* A Telegram account and the name of the bot of the Engine that you use.

## Check the namespaces

Run this command:

```
sysctl user.max_user_namespaces kernel.apparmor_restrict_unprivileged_userns
```

The first value must be more than 0. If the second line shows `= 1` (Ubuntu 23.10 and later), AppArmor can block the sandbox of Chromium. Then run these commands:

```
echo 'kernel.apparmor_restrict_unprivileged_userns = 0' | sudo tee /etc/sysctl.d/60-userns.conf
sudo sysctl --system
```

If the command shows no `kernel.apparmor_restrict_unprivileged_userns` line, the machine has no such limit. On Ubuntu 22.04, `sysctl` shows a `cannot stat` error for this key. This error is correct.

## 1. Get the files

```
git clone https://github.com/srjheam/olhio
cd olhio/collector/deploy
```

The `deploy` folder has the compose file, the settings and the seccomp file `chrome.json`. Keep all of them together.

## 2. Start the Collector

```
cp .env.example .env
```

Open `.env` in an editor. Set `GHCR_OWNER` to the GitHub account that publishes the images. Set `TZ` to your time zone, for example `America/Sao_Paulo`. Then run:

```
docker compose up -d
docker compose ps
```

Wait until `collector` shows `Up`. This takes about one minute. The Collector logs two warnings, because it has no plugin and it is not paired. It shows `healthy` only after step 3, because an unpaired Collector is not ready.

## 3. Pair

1. Open the chat with the bot of the Engine in Telegram. Send `/pairing_code`.
2. The bot answers with a short text and a command. The command looks like this:

   ```
   docker compose exec collector collector pair ABCD2345 /dns4/engine.example.com/tcp/4001/p2p/12D3Koo...
   ```

3. Run that command in the `collector/deploy` folder. The code is valid for 15 minutes and works once.
4. Send `/status` to the bot. After a few seconds, the bot shows no warning.

If the code expired, send `/pairing_code` again. A new code makes the old one invalid.

## 4. Install the plugins

A plugin is the program that accesses one Source. The Collector image has no plugin. Install `olx-br` and `facebook` from the plugin repository of Olhio. The repository URL and the two keys are in the [Olhio README](https://github.com/srjheam/olhio#facts-that-you-need). The Collector checks the signature of each plugin, and then it updates the plugins by itself. Add only a repository that you trust: its plugins run on your machine.

```
docker compose exec collector collector repo add <url> <primary_key> <backup_key>
docker compose exec collector collector plugin install olx-br facebook
```

Replace `<url>`, `<primary_key>` and `<backup_key>` with the values of the README.

## 5. Check

```
docker compose exec collector collector plugin list
```

The list shows `olx-br` and `facebook`. Within a few seconds the Collector sends its plugins to the Engine. When you create a Watch in the bot, the bot offers both Sources (the bot says "sites").

## Update and remove

* To update the Collector, run `docker compose pull` and `docker compose up -d`.
* To update plugins from files, build and install the new files again. A new install of the same name replaces the old files and keeps the data.
* To remove a plugin, run `docker compose exec collector collector plugin remove <name>`.
* To stop the Collector, run `docker compose down`. The state stays in the volume. To pair a Collector on a different machine, send `/pairing_code` and run the new command there.

## Problems

* `No usable sandbox!` in the logs: you changed or removed the seccomp file `chrome.json`, or the machine blocks "user namespaces". See [the check above](#check-the-namespaces) and [the configuration reference](configuration.md#docker-compose).
* `docker compose exec` says that the service is not running: run `docker compose up -d` in the `collector/deploy` folder.
* The log has `reason=unpaired`: send `/pairing_code` and pair again. [The reference](configuration.md#refusal) lists all reasons.
