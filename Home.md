Welcome to the [patchstorage.com](https://patchstorage.com) documentation! Here you will find some of the most important bits and pieces about not-so-obvious Patchstorage features and services.

If you find this documentation lacking or want to report a problem, please open a [new issue](https://github.com/patchstorage/patchstorage-docs/issues) on GitHub, and you can always reach out to us via [hello@patchstorage.com](mailto:hello@patchstorage.com) or [Discord](https://discord.gg/kZDasVY).

# Platform Secrets

This section is dedicated to platform-specific information. We encourage platform owners to expand this section to help their users kickstart their Patchstorage quest!

- [Platform: LV2 Plugins](https://github.com/patchstorage/patchstorage-docs/wiki/Platform:-LV2-Plugins)

# Patchstorage API

Patchstorage has a semi-complete Beta API for querying and uploading patches. If you need help using the API, please visit [our Discord server](https://discord.gg/Z5htBfW). Please subscribe to [Patchstorage developer notifications](https://landing.mailerlite.com/webforms/landing/p0u6u0) if you use the API in your projects.

## Patchstorage Beta API

- Documentation - [https://patchstorage.com/docs/beta/](https://patchstorage.com/docs/beta/)
- Endpoint - [https://patchstorage.com/api/beta/](https://patchstorage.com/api/beta/)

## Patchstorage Alpha API - Deprecated

- Will be shut down 2023Q1
- Documentation - [https://patchstorage.com/docs/alpha/](https://patchstorage.com/docs/alpha/)
- Endpoint - [https://patchstorage.com/api/alpha/](https://patchstorage.com/api/alpha/)

# Patchbot - Discord Bot

Patchbot is a Discord bot that can notify you directly via Discord DMs or on a specific channel on your Discord server once a new patch for a specific platform gets published on Patchstorage.

## Subscribing to Patchbot notifications

1. Add Patchbot to your server via [this link](https://discord.com/oauth2/authorize?client_id=983387089209024512&permissions=19456&scope=bot) or write a DM to Patchbot via [this link](https://discord.com/channels/@me/983498781012152370).
2. To see all available platforms and their IDs send `!patchbot platforms list`.
3. From a channel you want to receive notifications to or via DM send `!patchbot platforms add <platform_id>`.
4. To see your subscriptions, send `!patchbot platforms info` from a corresponding channel or via DM.
5. To unsubscribe from notifications, send `!patchbot platforms remove <platform_id>`.

## Patchbot Help

If at any point you are stuck, just send a help message to the bot, e.g. `!patchbot help` or `!patchbot help platforms`. If you find any issue with the bot, please contact us via [hello@patchstorage.com](mailto:hello@patchstorage.com).