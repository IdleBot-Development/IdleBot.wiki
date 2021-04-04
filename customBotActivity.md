## `customBotActivity`
|Option|Must be modified|Default Value|Version added|
---|---|---|---
|`type`|No|`watching`|v1.0.0|
|`message`|No|`idle players`|v1.0.0|

This is what the bot shows as its "activity status." `type` sets the activity type of the bot. This can `playing`, `watching`, or `listening`. If you do not want to the bot to have a status, set the type to `none`. `message` is the message that appears after the activity type. This can be any text. If you have `type` set to `none`, then `message` is ignored.

### Example
#### Config:
```yml
customBotActivity:
  type: watching
  message: idle players
```
#### Bot status:
![screenshot of IdleBot Discord status](https://github.com/IdleBot-Development/IdleBot/blob/master/wikiassets/status.png?raw=true)

---
[Back to main config page](https://github.com/IdleBot-Development/IdleBot/wiki/Config-Options)