Step0: setup environment and get base image (on Ubuntu16.04 PC)
* $sudo apt-get install  libncurses5 libncurses5-dev
* $git clone --depth=1 git://github.com/ivan0124/linux.git -b rpi-4.4.y
* $wget https://downloads.raspberrypi.org/raspbian/images/raspbian-2017-01-10/2017-01-11-raspbian-jessie.zip
* [[How to setup RPi3 for TPM2.0 development]]
* TPM2.0 original document --> https://github.com/ivan0124/Security/blob/master/Doc/TPM20_Embedded_SLB_9670_AppNote_Rev1.0_2017-03-16.pdf

Step1: patch for TPM2.0
* $cd linux
* $config.sh

Step2: set kernel config -> `.config`
* $ make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- olddefconfig
* $ make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- menuconfig

  Device Drivers [Enter] →

  Character devices [Enter] →

  TPM Hardware Support [M] & [Enter] →

  TPM Interface Specification 1.3 Interface TPM 2.0 FIFO Interface - native SPI
[M]

Step3: rebuild kernel and modules
* $ make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j8 zImage modules dtbs

Step4: pack all necessary files to sd_card folder and pack as `sd_card.tgz`
* $pack.sh

Step5: setup RPi3
* [[How to setup RPi3 for TPM2.0 development]]

Step6: copy `sd_card.tgz` and `RPi3_install.sh` to the RPi3(IP=10.1.112.15)
* $scp ./sd_card.tgz RPi3_install.sh pi@10.1.112.15:/home/pi
<pre>
default username/passowrd: pi/raspberry
</pre>
