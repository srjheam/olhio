# Collector configuration

The Collector keeps all its state in one directory, the state directory. It holds the libp2p key (`libp2p.key`), the network credential and the Engine address (`pairing.json`), and the plugins (`plugins.json` and `plugins/`) and the back-offs (`backoff.json`). Keep the directory in a volume. Do not share it. The Collector gives no step to copy it: to move a Collector, pair a new one.

The directory has mode `0700`. The first `collector plugin install` changes it to `0711`, so that a plugin can reach its own directories. A plugin cannot list the directory. The Collector files in it have mode `0600`.

## Host requirements

* Linux on amd64, with 2 GB of RAM, 1 vCPU and 10 GB of disk. A machine with less RAM, or with a busy CPU (CPU steal), loads each page slowly and gives `transient` errors.
* Docker Engine with the Compose plugin.
* Unprivileged "user namespaces". The sandbox of Chromium needs them. `user.max_user_namespaces` must be more than 0. On Ubuntu 23.10 and later, `kernel.apparmor_restrict_unprivileged_userns` must be 0, or AppArmor can block them. See [the tutorial](tutorial.md#check-the-namespaces).

## Environment variables

| Variable | Default | Meaning |
|---|---|---|
| `STATE_DIR` | `/var/lib/collector` | The state directory. |
| `HTTP_LISTEN` | `127.0.0.1:8081` | The address of the health server. |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error`. |
| `CONFIG_FILE` | `/etc/collector/collector.yaml` | The settings file. See [Settings](#settings). The file is optional. |
| `DISPLAY` | not set; `:99` in the image | The X display that plugins use. The image starts Xvfb on it. Without it, a plugin starts its own Xvfb. |

The Collector writes JSON logs to standard output.

## Docker Compose

The `deploy/` folder of the Collector has a compose file, `.env.example` and a commented `collector.yaml`. Copy `.env.example` to `.env`, set it, and run `docker compose up -d`.

* The image has the Collector, Debian Chromium and Xvfb. It has no plugin. The entrypoint starts Xvfb, then the Collector.
* The container starts as root with `cap_drop: [ALL]` and `cap_add: [SETUID, SETGID, CHOWN]`. The Collector gives each plugin its own UID.
* The compose file sets `security_opt: [seccomp=./chrome.json]`. `chrome.json` is the default seccomp rules of Docker with extra system calls for the sandbox of Chromium. Do not drop it and do not set `seccomp=unconfined`. Without the file, Chromium fails with `No usable sandbox!`. Keep `chrome.json` in the same folder as the compose file.
* The compose file needs the files of the `deploy/` folder. Use a full checkout of the repository.
* The compose file sets `shm_size: 1g` for Chromium, `init: true` to reap orphan Chromium processes, and `restart: unless-stopped`. It sets no memory limit.
* The state directory is the volume `state`.
* `.env` sets `TZ`, `LANG` and `LOG_LEVEL`.

## Settings

`collector.yaml` is optional. Each setting has a default.

```yaml
max_jobs: 1            # jobs at the same time on this Collector, at least 1
plugin_config:
  olx-br:              # the section that the plugin gets in declare, as JSON
    some_setting: 1
```

The Collector runs at most `max_jobs` jobs at the same time, and at most one job for each Source.

## Commands

* `collector` runs the daemon.
* `collector pair <code> <engine-address>` redeems the pairing code that the bot gave you. It stores the network credential and the Engine address. A running daemon connects within a few seconds. Use the address from the bot. It ends with `/p2p/<peer ID>`.
* `collector repo add <url> <primary_key> <backup_key>` adds a Plugin repository. `collector repo remove <url>` removes it. `collector repo list` shows the repositories. See [Plugin repositories](#plugin-repositories).
* `collector plugin install <name>[@<version>] …` installs plugins from the repositories. A version pins the plugin. `collector plugin update [<name>]` updates the plugins now.
* `collector plugin install <file>` installs a plugin from a zip file. `collector plugin install -` reads the zip from standard input. See [Plugins](#plugins).
* `collector plugin list` shows each plugin, its version and its license. It adds a note for a plugin that does not update, and a warning when you removed the repository of the plugin.
* `collector plugin remove <name>` removes a plugin. It also deletes the browser data, the sessions and the state of the plugin.
* `collector health` exits with 0 when the daemon is ready. Use it as the container health check.

## Plugins

The Collector image has no plugin. A Collector with no plugin logs one warning when it starts. Install a plugin from a file:

```
collector plugin install olx-br_1.0.0_linux_amd64.zip
```

The command shows the manifest (`plugin.json`) of the package and this warning: `unsigned plugin from a file; it does not update`. A package from a file has no signature. Install only a package that you trust. The plugin runs on your machine and can read the sessions of its own Source.

* The package has `plugin.json`, the executable, `LICENSE` and `THIRD_PARTY_NOTICES`. `plugin.json` has `format` (1), `name` (the Source name), `version`, `protocol_major`, `os`, `arch`, `entrypoint` and `license` (an SPDX ID). The Collector ignores other fields and other files.
* The Collector refuses a package in these cases. It then installs nothing and leaves no file:
  * A file path leaves the plugin folder.
  * An entry is not a regular file or a folder (a symbolic link, for example).
  * The package is bigger than 256 MiB, or has more than 1000 entries.
  * A file is bigger than the size that the package declares.
  * `plugin.json` is not valid for this Collector and this machine.
* The Collector sets the file modes itself. The package cannot ask for a mode.
* One Collector has one plugin for each Source name. A new install of the same name replaces the files of the plugin. It keeps the UID and the data. The Collector never gives a UID to a second plugin, also after a remove.
* The Collector gives each plugin a fixed UID from 40000 to 49999. The plugin process runs with this UID and has a clean environment. Its `TMPDIR` is its state folder, and its umask is `077`.
* A plugin owns only its browser data folder and its state folder. It can read and run its install folder, but it cannot change it. It cannot open the folders of other plugins, the network credential or the libp2p key.
* `collector plugin install` and `collector plugin remove` must run as root, because they give folders to the plugins. Without root they stop at once with an error. Two of these commands at the same time wait for each other. The Collector image runs as root with only the capabilities `SETUID`, `SETGID` and `CHOWN`.
* When the Collector starts, it starts one process for each plugin and asks it for `declare`. It gives the plugin its section `plugin_config.<name>`. When the name, the version or the Protocol major version differs from `plugin.json`, the Collector does not use the plugin and logs why. The Collector starts a plugin that stops again after 5 seconds. It sees a new or removed plugin within a few seconds, and it sends the new declaration to the Engine. It stops a plugin in two steps. First it closes the plugin input, so the plugin cancels its work. After 5 seconds it kills the process.

## Plugin repositories

A Plugin repository is a list of plugins that its publisher signs. The Collector has no repository until you add one. Add only a repository that you trust: its plugins run on your machine.

```
collector repo add https://example.com/releases/download/index <primary_key> <backup_key>
collector plugin install olx-br facebook
```

* The URL is the folder of `index.json` and `index.json.sig`. It must use https. The keys are the ed25519 public keys of the publisher, in base64. Get them from the publisher.
* `collector plugin install <name>` takes the newest version for this machine and this Protocol major version. If more than one repository has the name, the first repository that you added wins. `<name>@<version>` installs that version and pins it. A name with no version removes the pin.
* A plugin name is a Source name. To install a file that has a name like a Source name, write `./` before it.
* The Collector installs a package only when all checks pass:
  * The primary key signed `index.json`.
  * The index has a key statement that the backup key signed. The serial of the statement is not lower than the highest serial that the Collector saw.
  * The download has the size and the SHA-256 of the index, and the Collector reads at most that size.
  * `plugin.json` in the zip is the same as the index entry.
  * The zip passes all checks of a file install.
* The URLs of the index and the downloads must use https. The Collector does not follow a redirect to another scheme. Each request has a time limit of 10 minutes. The index can have at most 4 MiB.
* When the publisher loses the primary key, it signs a new key statement with the backup key and the next serial. The Collector then stores the new primary key and no longer trusts the old one. You do nothing. If the publisher loses the backup key, add the repository again with new keys.
* At start and every 6 hours, the Collector updates each plugin that has no pin. It takes the newest version in the repository of the plugin, with the same Protocol major version. A plugin that runs a job waits for the next time. A failed download, signature or hash gives a warning in the log. The installed version stays.
* A plugin from a file never updates. A plugin of a removed repository stays installed, does not update, and `collector plugin list` shows a warning.
* The Collector keeps no old zip file. To go back, run `collector plugin install <name>@<version>`.

A repository can only name plugins. An index cannot give a path on your machine.

## Connection

The Collector connects out to the Engine. It needs no open port. It holds the Lead lease with heartbeats. When the Engine does not give it the lease, it works as a normal member and asks again when the lease ends. When the connection drops, it connects again after 5 seconds.

## Jobs

The Engine sends the Search and Lookup jobs to the Collector that holds the Lead lease. The Collector runs each job through its plugin and sends the result directly to the Engine. A job waits while `max_jobs` jobs run or its Source has a job. When the Engine does not answer, the Collector tries to send the result again every 5 seconds. The Engine refuses a result for a job that it sent again, and the Collector then drops that result.

## Back-off

When a plugin ends a job with the error `blocked` or `rate_limited`, the Collector runs no job on that Source until the time in `retry_after`. Without `retry_after`, it pauses for 15 minutes. Each next error in a row doubles the time, up to 6 hours. A job on a paused Source ends at once with a failed result. A job with no error ends the pause.

Each Source also has a slow level from 0 to 3. A job that ends with `blocked` or `rate_limited` raises the level by 1. The gap between two jobs of the Source is the page delay of the plugin × 2^level, so the Source restarts slowly after a pause. A job with no error lowers the level by 1. Other errors do not change it.

The Collector keeps the pauses and the slow levels in `backoff.json` in the state directory, so a restart keeps them.

## Refusal

The Engine can refuse the Collector. The Collector then logs one line with the reason, for example `reason=unpaired`, and `/readyz` returns 503. It tries again after 10 minutes. When you run `collector pair` again, it tries at once.

| Reason | Meaning |
|---|---|
| `unpaired` | The Engine does not know the network credential. You disconnected the Collector, or you deleted your data. Pair again. |
| `customer_deleted` | You deleted your data with `/delete_my_data`. The Engine refuses this Collector from now on. |
| `customer_suspended` | The bot is not in your chat, so your Customer stays suspended. The suspension ends when you send `/start` again. |
| `rate_limited` | This address made too many calls. Wait one minute. |
| `protocol_major_mismatch` | The Engine and the Collector have different versions of Protocol. Update the older one. |

## Health

* `/healthz` returns 200 when the process runs.
* `/readyz` returns 200 when the Engine is reachable and does not refuse the Collector. Otherwise it returns 503.
