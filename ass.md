判断I帧if(0x07 == (((unsigned char)pcbuffer[4]) & 0x1F)){ } yuv文件大小 width * height *3 / 2

busybox top -d 1 1 m 查看cpu使用情况

android 触控节点存放位置 /dev/input/enent*

可使用 getevent -l enent* 来查看获取数据

/proc/bus/input/devices 可以查看输入系统的节点地址

selinux

xxx模块

打包模块 vendor/isolution/customer/IST_0401/build_packages_customer.mk

device/mt966/mt9950/sepolicy/file_contexts device/mt966/mt9950/sepolicy/xxx.te

system/sepolicy/public/domain.te system/sepolicy/public/xxx.te

28 Android 9.0 (Pie) system/sepolicy/prebuilts/api/28.0/public/domain.te system/sepolicy/prebuilts/api/28.0/public/xxx.te 

system/sepolicy/prebuilts/api/28.0/private/compat/26.0/26.0.ignore.cil 

system/sepolicy/prebuilts/api/28.0/private/compat/27.0/27.0.ignore.cil

system/sepolicy/private/compat/27.0/27.0.ignore.cil
