# bulletin

The public bug and feature tracker for [firestarter](https://firestartermc.com), a Minecraft survival server for Java and Bedrock players.

The server's code lives in private repositories, so there is no code here. This repository exists so that players and staff can see what is broken, what is planned and what has been fixed.

## Where does it go?

| I want to | Go to |
| --- | --- |
| Report a bug, or say that I cannot connect | [Bug report](https://github.com/firestarter/bulletin/issues/new?template=bug.yml) |
| Suggest a feature | [Feature request](https://github.com/firestarter/bulletin/issues/new?template=feature.yml) |
| Report a dupe, an exploit or a way to crash the server | A ticket on [Discord](https://discord.gg/yzj9HrF). Never post these here. |
| Report a player, appeal a punishment or ask about a purchase | A ticket on [Discord](https://discord.gg/yzj9HrF) |
| Ask how something works | The [handbook](https://firestartermc.com/handbook) or Discord |

## Writing a good report

- Search the [existing issues](https://github.com/firestarter/bulletin/issues?q=is%3Aissue) first, closed ones included.
- Say what happened in words. A screenshot or video alone cannot be searched.
- Say whether you play on Java or Bedrock, and which game version, launcher and mods you use.
- If you were disconnected with "Network Protocol Error", click **Open Report Directory** on the disconnect screen and attach the newest `disconnect-...-client.txt` file.
- Put commands in backticks, like `` `/kill @e[type=item]` ``. Outside backticks GitHub turns selectors such as `@e` and `@a` into mentions of real GitHub users, and a number such as `#7` into a link to issue 7.
- This tracker is public. Do not post base coordinates, IP addresses, e-mail addresses or receipts.

## Titles

Short, and starting with the feature when there is one: `pets: ...`, `shops: ...`, `boombox: ...`, `nebula: ...`, `discord: ...`. The issue type (Bug or Feature) already says what kind of issue it is, so a `bug:` or `feat:` prefix is not needed.

## What the states mean

| State | Meaning |
| --- | --- |
| Open | Confirmed or waiting to be looked at. |
| Open with `pending deployment` | Fixed in code, but not live on the server yet. |
| Closed as completed | The fix or feature is live. The closing comment says what changed. |
| Closed as not planned | It will not be done. The closing comment says why. |
| Closed as duplicate | Tracked in the linked issue. |
