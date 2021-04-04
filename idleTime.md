## `idleTime`
|Option|Must be modified|Default Value|Version added|
---|---|---|---
|`defaultIdleTime`|No|`120`|v1.0.0|
|`minimumIdleTime`|No|`20`|v1.0.0|
|`maximumIdleTime`|No|`600`|v1.0.0|

`defaultIdleTime` is the default time (in seconds) that a player must be idle for them to be considered AFK (assuming they have auto AFK mode enabled). `maximumIdleTime` is the maximum idle time (in seconds) a player can set with the `/idlebot afktime` command, and `minimumIdleTime` is the minimum. `defaultIdleTime` must be in between the maximum and minimum (or equal). The minimum must be at least `5` and the maximum must be at most `86400`.

### Examples:
#### Valid (maximum<=86400, minimum>=5, minimum<=default<=maximum)
```yml
idleTime:
  defaultIdleTime: 120
  minimumIdleTime: 20
  maximumIdleTime: 600
```
#### Valid (maximum<=86400, minimum>=5, minimum<=default<=maximum)
```yml
idleTime:
  defaultIdleTime: 5
  minimumIdleTime: 5
  maximumIdleTime: 5
```
#### Invalid (default is less than the minimum)
```yml
idleTime:
  defaultIdleTime: 15
  minimumIdleTime: 20
  maximumIdleTime: 600
```

---
[Back to main config page](https://github.com/IdleBot-Development/IdleBot/wiki/Config-Options)