## how to reset the visual odometry during flight:

execute following commands in order:
```
$ rosservice call /zed/reset_tracking "{}"
$ rosservice call /zed/reset_odometry "{}" 
```