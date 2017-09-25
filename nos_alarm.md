# nOS_Alarm

```c
void        nOS_InitAlarm       (void);
void        nOS_AlarmTick       (void);
void        nOS_AlarmProcess    (void);
nOS_Error   nOS_AlarmCreate     (nOS_Alarm *alarm, nOS_AlarmCallback callback, void *arg, nOS_Time time);
nOS_Error   nOS_AlarmDelete     (nOS_Alarm *alarm);
nOS_Error   nOS_AlarmSetTime    (nOS_Alarm *alarm, nOS_Time time);
nOS_Error   nOS_AlarmSetCallback(nOS_Alarm *alarm, nOS_AlarmCallback callback, void *arg);
```
