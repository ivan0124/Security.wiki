**Step0**: Burn image to SD card
* [[How to burn RPi3 image to SD card]]

**Step0**: Mouse and Keyboard Settings (Press Desktop left/upper Raspberry icon)
<pre>
   Preferences [Enter] →

   Mouse and Keyboard Settings [Enter] →

   Keyboard Layout [Enter] →  (United States, English(US, alternative inernational)
</pre>

**Step1**: Enable SSH
* `sudo raspi-config`

   -> Advanced Option -> SSH

**Step2**: enable `/home/pi` write permission for scp
* chmod a+w /home/pi 

**Step3**: in `/home/pi`, get new kernel and driver modules from PC

* run [[How to rebuild linux kernel for TPM2.0 on RPi3]] Step4 intruction

**Step4**: in `/home/pi`, run script to install new kernel and driver modules
* $RPi3_install.sh

**Step5**: edit `/boot/config.txt` -> dtparam=spi=on

**Step6**: reboot
* $reboot

**Step7**: check log to verify TPM2.0 is enabled
* $ demsg | grep tpm
<pre> 
This message means TPM2.0 is enabled.
[some tick value] tpm_spi_tis spi0.1: 2.0 TPM (device-id 0xB892, rev-id 16)
[some tick value] tpm_spi_tis spi0.1: A TPM error (256) occurred continueselftest
[some tick value] tpm_spi_tis spi0.1: Firmware has not started TPM
</pre>

**Step8**: install TPM2.0-TSS
* [[How to build and install TPM2.0-TSS on RPi3]]

**Step9**: install tpm2.0-tools
* [[How to build and install tpm2.0-tools on RPi3]]

**Step10**: test via scripts
* [[How to test TPM2.0 via scripts on RPi3]]
