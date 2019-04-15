Step0: Mouse and Keyboard Settings (Press Desktop left/upper Raspberry icon)
<pre>
   Preferences [Enter] →

   Mouse and Keyboard Settings [Enter] →

   Keyboard Layout [Enter] →  (United States, English(US, alternative inernational)
</pre>

Step1: Enable SSH
* `sudo raspi-config`

   -> Advanced Option -> SSH

Step2: enable `/home/pi` write permission for scp
* chmod a+w /home/pi 