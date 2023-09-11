# Tavern Commands
Tavern's commands are separated by concern, such as player, player character, game master, and admin. Tavern's command documentation uses Microsoft's [command-line syntax key](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/command-line-syntax-key):

| Notation                        | Description                                                  |
| :------------------------------ | :----------------------------------------------------------- |
| Text without brackets or braces | Items must be typed as shown                                 |
| \<Text inside angle brackets\>  | Placeholder for values that you must supply                  |
| [Text inside square brackets]   | Optional values you can supply                               |
| {Text inside braces}            | Set of required items. You must choose one.                  |
| Vertical bar (`\|`)             | Separator for mutually exclusive items. You must choose one. |

## Player Commands
These commands are meant for any player to use. They handle campaign creation, membership, and joining and leaving sessions.

| Command                         | Description                                   |
| :------------------------------ | :-------------------------------------------- |
| /tavern help [page_number]      | Show help page                                |
| /tavern create <campaign_name>  | Creates a campaign                            |
| /tavern enter <campaign_name>   | Joins an active campaign session              |
| /tavern leave                   | Leaves an active campaign session             |
| /tavern abandon <campaign_name> | Abandon and uninvite yourself from a campaign |

## Campaign Commands
These commands are meant for game masters. They handle starting and stopping sessions and configuring campaign settings.

| Command                             | Descriptions                                                       |
| :---------------------------------- | :----------------------------------------------------------------- |
| /campaign                           | Provides information about your campaign and players               |
| /campaign start                     | Allows other players to join                                       |
| /campaign end                       | Removes all player characters and prevents them from joining       |
| /campaign name <campaign_name>      | Sets the name of your campaign                                     |
| /campaign limit <player_limit>      | Sets the maximum amount of players that can be active in a session |
| /campaign privacy {public\|private} | Sets whether players require an invite to join your campaign       |
| /campaign setspawn                  | Sets the campaign's spawn to your current location                 |

## Session Commands
These commands are meant for game master in-session. They handle everything related to running a session.

| Command           | Description                                |
| :---------------- | :----------------------------------------- |
| /session stoptime | Freezes the current world time<sup>1</sup> |

<sup>1</sup> These commands affect everyone in the same world as you.