This is a page to describe the currently maintained and active roster of bots.

## Dumb Bot

Dumb Bot is a barebones chat bot with a few functions for niche situations. It's most active feature is scraping YouTube for a YouTube video and posting the link into the Discord channel the command was received. It also handles other functionality like deferring certain information from the channel room to WebHook-based bots like the Dota 2 Bot.

## Dota 2 Match Bot

The Dota 2 Match Bot is a daemon process that takes in users' Dota 2 player IDs and scans the [OpenDota](https://opendota.com/) API to see if the user has played a match recently. It records their last match and will continuously look for new matches to post to the channel. This is handy to keep up to date on your friends' matches as there's no way within Dota 2 to keep up on that info without looking at their recent games.