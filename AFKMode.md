## `AFKMode`
|Option|Must be modified|Default Value|Version added|
---|---|---|---
|`autoAFKEnabled`|No|`true`|v1.1.0|
|`manualAFKEnabled`|No|`true`|v1.1.0|
|`defaultAFKMode`|No|`auto`|v1.1.0|
|`alertAutoTimeoutEnabled`|No|`false`|v1.3.0|

If `autoAFKEnabled` is set to true, players will be able to be set AFK automatically when they don't move if they choose to. If it is false, they will be able to be marked AFK only by manually running `/idlebot afk`. `manualAFKEnabled ` is similar, but determines if players can manually set themselves AFK instead. `defaultAFKMode` is the mode the player will use when they first link IdleBot. This can be set to `auto` or `manual`. It must not be something you disabled with one of the first two options.

`alertAutoTimeoutEnabled` determines whether players can set IdleBot to send alerts to them repeatedly after a player-configured timeout.

### Examples (do not include `alertAutoTimeoutEnabled` because it is independent):
#### Valid (users can use only auto AFK)
```yml
AFKMode:
  autoAFKEnabled: true
  manualAFKEnabled: false
  defaultAFKMode: auto
```
#### Valid (users can use only manual AFK)
```yml
AFKMode:
  autoAFKEnabled: false
  manualAFKEnabled: true
  defaultAFKMode: manual
```
#### Invalid (manual AFK is disabled but the default is set to manual AFK)
```yml
AFKMode:
  autoAFKEnabled: true
  manualAFKEnabled: false
  defaultAFKMode: manual
```

---
[Back to main config page](https://github.com/IdleBot-Development/IdleBot/wiki/Config-Options)