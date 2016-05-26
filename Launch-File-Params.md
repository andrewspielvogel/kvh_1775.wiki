rate : Rostopic broadcast rate - Rate (hz) of publishing on gyro_data topic. Default is 10 hz.

port : Serial port to connect to. Default is /dev/ttyUSB0.

baud : Sensor baud rate. Default is 921600.

instr_align : Instrument frame to vehicle frame rotation. Default is identity. (Input in launch file as a comma separated string of 9 doubles.)

gains : Gains for sensor bias and attitude estimation. (Input in launch file as a comma separated string of 5 doubles.) Order is "acc,b_acc,b_ang,b_z,R_bar".

log_loc : Directory for writing log files to. Default is /var/log/KVH.