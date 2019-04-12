Step1:
* `$sudo modprobe configs`

Step2:
* you should then find `/proc/config.gz` 

Step3 (RPi3 IP=`10.1.112.15`, PC folder=`~/RPi3/linux`):
* scp pi@10.1.112.15:/proc/config.gz ./