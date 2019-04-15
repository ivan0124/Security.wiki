* Username: pi
* Password: raspberry

Step0:
* $sudo apt-get install  libncurses5 libncurses5-dev
* $git clone --depth=1 git://github.com/ivan0124/linux.git -b rpi-4.4.y
* $wget https://downloads.raspberrypi.org/raspbian/images/raspbian-2017-01-10/2017-01-11-raspbian-jessie.zip

Go to `./linux` (config.sh)
* cp ../RPi_3_SPI_TPM_Driver_And_Automatic_Driver_Load.patch ./
* patch -p1 < RPi_3_SPI_TPM_Driver_And_Automatic_Driver_Load.patch

Enable RPi3 SSH
* `sudo raspi-config`

   -> Advanced Option -> SSH

Step1 (**in RPi3**):
* `$sudo modprobe configs`

Step2(**in RPi3**):
* you should then find `/proc/config.gz` 

Step3(**in PC**):
* go to PC folder: `~/RPi3/linux`

Step4 (**in PC**, RPi3 IP=`10.1.112.15`):
* $scp pi@10.1.112.15:/proc/config.gz ./

Step5(in PC):
* $zcat ./config.gz > .config

Step6(in PC):
* $KERNEL=kernel7

Step7(in PC):
* $ make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- olddefconfig
* $ make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- menuconfig

* Device Drivers [Enter] →
* Character devices [Enter] →
* TPM Hardware Support [M] & [Enter] →
* TPM Interface Specification 1.3 Interface TPM 2.0 FIFO Interface - native SPI
[M]

Step8(in PC), build code:
* $ make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j8 zImage modules dtbs

Step9(in PC):
<pre>
$make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- modules_install INSTALL_MOD_PATH=./sd_card
$scripts/mkknlimg arch/arm/boot/zImage ./sd_card/boot/kernel7.img
$cp arch/arm/boot/dts/*.dtb ./sd_card/boot/
$cp arch/arm/boot/dts/overlays/*.dtb* ./sd_card/boot/overlays
</pre>

Step10(in PC):
* tar cvzf sd_card.tgz ./sd_card/

Step11(in RPi3)
* chmod a+w /home/pi 

Step12(in PC):
* scp ./sd_card.tgz pi@10.1.112.15:/home/pi

Step13(in RPi3):
* tar xvzf ./sd_card.tgz
* sudo rm -rf /lib/firmware
* sudo rm -rf /lib/modules
* sudo rm -rf /boot/overlays
* sudo cp -rf ./sd_card/lib/firmware/ /lib
* sudo cp -rf ./sd_card/lib/modules/ /lib
* sudo cp -rf ./sd_card/boot/* /boot
* sync

Step14(in RPi3):
* edit `/boot/config.txt`  -> dtparam=spi=on
