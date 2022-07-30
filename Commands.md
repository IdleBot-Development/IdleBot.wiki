## Alerts

For each of the commands below, if the last argument (`<true|false>`) is false, it will turn the respective alert off and you will not receive messages about it.

For all of these commands, you can run `/ib ...`  instead of `/idlebot ...`.

| Command Usage | Description |
| ---------------------------------------- | ----------------------------------------------------------------------------------------- |
| `/idlebot alert advancement <true\|false>` | When set to true, you will be notified if you get the specified advancement while AFK (see the Advancement Alert section for details) |
| `/idlebot alert damage <true\|false>` | When set to true, you will be notified if you take damage of any kind while AFK |
| `/idlebot alert death <true\|false>` | When set to true, you will be notified if you die while AFK |
| `/idlebot alert inventory <true\|false>` | When set to true, you will be notified if your inventory is full while AFK. (this means every slot in your inventory is completely full) |
| `/idlebot alert toolbreak <true\|false>` | When set to true, you will be notified if you break a tool while AFK |
| `/idlebot alert xp <true\|false>` | When set to true, you will be notified if you reach the specified XP level while AFK (see the XP Level Alert section for details) |
| `/idlebot alert xlocation <true\|false>` | When set to true, you will be notified when you have entered the area past a specified x distance while AFK (see the Location Alert section for details) |
| `/idlebot alert zlocation <true\|false>` | When set to true, you will be notified when you have entered the area past a specified z distance while AFK (see the Location Alert section for details) |

### Advancement Alert
To set the advancement you to be notified of, run `/idlebot advancement <vanilla advancement|"all"|"non-recipe">`. All will notify you of all advancements and recipe-book-gains while AFK. Non-recipe will notify you of all advancements while AFK.

### Location Alert
To set the location you want to go to, run `/idlebot location <x|z> <coordinate (must be between -50,000,000 and 50,000,000)>`. For example, if you want to receive an alert when you cross x = 500, run `/idlebot location x 500`.

### XP Level Alert
To set the XP level you want to be notified at, run `/idlebot xplevel <desired xp level>`. For example, if you want to receive an alert when you reach level 30, run `/idlebot xplevel 30`.

### Info Command
To view your current settings, type `/idlebot info`.

### Clear Data Command
Running `/idlebot cleardata` will clear all the data you have with this plugin (eg. Discord ID, your alerts, general afk settings). It will ask if you are sure before clearing the data. 

## General AFK
| Command Usage | Description |
| ---------------------------------------- | ----------------------------------------------------------------------------------------- |
| `/idlebot channel <public\|private>` | When set to private, all alerts will be sent to you privately instead of the designated server channel. When set to public, which is default, all alerts will be sent to the specified server channel. |
| `/idlebot afk <true\|false>` | If you are in the manual afkmode, setting the value to true will manually make you afk, and setting it to false will manually make you not afk. This is set to "false" by default. |
| `/idlebot afkmode <auto\|manual>` | When set to auto, you will automatically become afk if you are idle for the specified amount of time. When set to manual, you will need to manually set whether you are afk with the `/idlebot afk` command. |
| `/idlebot afktime <time in seconds>` | This command will set the amount of time you need to be idle will in the auto afkmode to be considered afk. The time specified must be within the minimum and maximum afktime set by the server admin. |
| `/idlebot alerttimeout <time in seconds>` | This command will set the amount of time between alerts of the same type. IdleBot will wait this number of seconds before alerting you again\*. Set to 0 to prevent IdleBot from repeating alerts until you become AFK again. |

\* There is no repeat delay regardless of the set timeout for **advancement alerts**, **death alerts**, or **item break alerts**. These alerts will be sent every time they happen.

## Admin-Only
| Command Usage | Description |
| ---------------------------------------- | ----------------------------------------------------------------------------------------- |
| `/idlebot cleardata [player username \| @online \| @offline]` | See the General AFK section for basic use of this command. The additional argument allows you to clear data for the player you specify, all players currently online (@online), or all players who have ever joined the server (@offline). Note that an offline player's data will not actually be cleared until they join the server again. This is because of a limitation in the Spigot API. |