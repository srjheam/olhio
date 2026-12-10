# Use Olhio from your AI agent

Your AI agent can use your saved searches and alerts through MCP. The MCP server runs on the computer of the owner. Your agent reaches it with SSH. Your SSH key opens one command only, and the command works for your account only.

## What you need

* An SSH key pair for Olhio. Make it with `ssh-keygen -t ed25519 -f ~/.ssh/olhio`.
* Your account on the bot. Send `/start` to the bot, then `/link_code`.
* The owner adds your public key and your code. Send both to the owner in a private Telegram message. Send the file `~/.ssh/olhio.pub`, never the file `~/.ssh/olhio`.

## Add the server to your agent

The server command is:

```
ssh -T -i ~/.ssh/olhio olhio-mcp@<server>
```

Ask the owner for `<server>`. Then add this command as an MCP server of type `stdio` in your agent. For Claude Code, run:

```
claude mcp add olhio -- ssh -T -i ~/.ssh/olhio olhio-mcp@<server>
```

Other agents use the same command in their MCP settings.

## What your agent can do

The tools work on your account. They let your agent:

* check your Collector and list the sites that it covers,
* search for places and create, change, pause, resume and delete saved searches,
* list followed listings, show their details, and stop following and follow again,
* read your alerts, and wait for new ones.

Your agent tells you what it does. To stop the access, ask the owner to remove your key.
