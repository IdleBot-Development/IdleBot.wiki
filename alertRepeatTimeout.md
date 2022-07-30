## `alertRepeatTimeout`
|Option|Must be modified|Default Value|Version added|
---|---|---|---
|`defaultAlertRepeatTimeout`|No|`20`|v1.3.0|
|`minimumAlertRepeatTimeout`|No|`10`|v1.3.0|
|`maximumAlertRepeatTimeout`|No|`120`|v1.3.0|

`defaultAlertRepeatTimeout` is the default time (in seconds) between alerts for players who enable alert repeating. `maximumAlertRepeatTimeout` is the maximum time (in seconds) between alerts for players who enable alert repeating, and `minimumAlertRepeatTimeout` is the minimum. `defaultAlertRepeatTimeout` must be in between the maximum and minimum (or equal). The minimum must be at least `5` and the maximum must be at most `86400`. Players will be able to set their time to 0 regardless of what you set here. This disables alerts from repeating for the player.

### Examples:
#### Valid (maximum<=86400, minimum>=5, minimum<=default<=maximum)
```yml
alertRepeatTimeout:
  defaultAlertRepeatTimeout: 20
  minimumAlertRepeatTimeout: 10
  maximumAlertRepeatTimeout: 120
```
#### Valid (maximum<=86400, minimum>=5, minimum<=default<=maximum)
```yml
alertRepeatTimeout:
  defaultAlertRepeatTimeout: 5
  minimumAlertRepeatTimeout: 5
  maximumAlertRepeatTimeout: 5
```
#### Invalid (default is less than the minimum)
```yml
alertRepeatTimeout:
  defaultAlertRepeatTimeout: 15
  minimumAlertRepeatTimeout: 20
  maximumAlertRepeatTimeout: 600
```

---
[Back to main config page](https://github.com/IdleBot-Development/IdleBot/wiki/Config-Options)