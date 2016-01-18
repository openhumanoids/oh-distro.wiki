The messaging for state estimation with Valkyrie can remain largely the same as for the Atlas


***
# s

What we have used with Atlas since 2014. Note that state-sync will need to be entirely re-written for Valk as it contains hardware specific features e.g. using the duplicate Atlas arm sensors:
![State Estimation Mode 1](images/se_mode_1.png)


***

The mode that allows use of IHMC's controller - with pronto providing an alternative state estimate:
![State Estimation Mode 2](images/se_mode_2.png)


***

This mode is really only for running off of logs. It uses the same signals exposed by ros_control but provided by NASA's ROS messages:
![State Estimation Mode 3](images/se_mode_3.png)


***

This is the target for Valkyrie. 
![State Estimation Mode 4](images/se_mode_4.png)
