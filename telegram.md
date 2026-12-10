# Telegram commands

Send these commands to the Olhio bot. Telegram also shows them in its command menu.

| Command | What it does |
|---|---|
| `/start` | Starts the bot and creates your account. |
| `/help` | Shows the help. |
| `/language` | Changes the language. |
| `/pairing_code` | Gives a code to connect your Collector. |
| `/status` | Checks your Collector. |
| `/new` | Creates a saved search. |
| `/watches` | Shows your saved searches. |
| `/link_code` | Gives a code for another app, for example your AI agent. |
| `/link` | Uses a code from another app. |
| `/unlink` | Removes this chat from your account. |
| `/delete_my_data` | Deletes your account in every app. |

To connect your Collector, send `/pairing_code`. The bot answers with a code and an address. Then run this command on your computer:

```
docker compose exec collector collector pair <code> <address>
```

The [Collector tutorial](https://github.com/srjheam/olhio/blob/main/collector/docs/tutorial.md) shows all steps.
