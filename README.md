# Olhio

Olhio watches second-hand sites for you. You save a search with words, a price range and places. You get an alert on Telegram when a new listing matches, or when the price of a followed listing drops.

Olhio has a service that the owner runs, a Telegram bot, and your Collector. Your Collector is the program on your computer that visits the sites. It runs in a Docker container.

## Start here

* Set up everything with your AI agent: paste [WIZARD.md](https://github.com/srjheam/olhio/blob/main/WIZARD.md) into it. The agent does the steps with you.
* Set up your Collector by hand: [the Collector tutorial](https://github.com/srjheam/olhio/blob/main/collector/docs/tutorial.md).
* Use Olhio from your AI agent: [MCP setup](https://github.com/srjheam/olhio/blob/main/mcp.md).
* Use the bot: [the Telegram commands](https://github.com/srjheam/olhio/blob/main/telegram.md).

## Facts that you need

| Name | Value |
|---|---|
| Collector image | `ghcr.io/srjheam/collector:latest` |
| Plugin repository | `https://github.com/srjheam/olhio/releases/download/index` |
| Primary public key | `kd0ZofOF8xq2AWSx5kz4aK5iA6iVeQOuiFGuDDmb3fY=` |
| Backup public key | `Jymp+0UvccW/rRbs7tcLvQlM0DHLU/+pIp2WD7sNWCQ=` |

The owner of the service fills the `TODO` values. Ask the owner when you see one.

## Licence

The code is under the MIT licence. See [LICENSE](https://github.com/srjheam/olhio/blob/main/LICENSE). The Collector image and the plugins hold the licence texts of the software that they use in a `THIRD_PARTY_NOTICES` file.
