## `messageChannels`
|Option|Must be modified|Default Value|Version added|
---|---|---|---
|`publicChannelMessagesEnabled`|No|`true`|v1.1.0|
|`privateChannelMessagesEnabled`|No|`true`|v1.1.0|
|`defaultMessageChannel`|No|`public`|v1.1.0|

If `publicChannelMessagesEnabled` is set to true, players will be able to receive IdleBot alerts in the public channel you set. If it is false, they will be able to receive alerts only in direct messages. `privateChannelMessagesEnabled` is similar, but with direct messages instead. `defaultMessageChannel` is the channel that the user will receiver alerts in when they first link IdleBot. This can be set to `public` or `private`. It must not be something you disabled with one of the first two options.

### Examples:
#### Valid (users can have only public alerts)
```yml
messageChannels:
  publicChannelMessagesEnabled: true
  privateChannelMessagesEnabled: false
  defaultMessageChannel: public
```
#### Valid (users can have only private alerts)
```yml
messageChannels:
  publicChannelMessagesEnabled: false
  privateChannelMessagesEnabled: true
  defaultMessageChannel: private
```
#### Invalid (private alerts are disabled but the default is set to private alerts)
```yml
messageChannels:
  publicChannelMessagesEnabled: true
  privateChannelMessagesEnabled: false
  defaultMessageChannel: private
```

---
[Back to main config page](https://github.com/IdleBot-Development/IdleBot/wiki/Config-Options)