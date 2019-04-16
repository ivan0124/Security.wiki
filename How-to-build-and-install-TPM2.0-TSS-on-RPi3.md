Step0: in the `RPi3`, run this instruction to install tools and library
* install TPM2.0 driver -> [[How to rebuild linux kernel for TPM2.0 on RPi3]]
* $sudo apt-get update
* $sudo apt-get install build-essential libtspi-dev autoconf autoconf-archive automake libtool libcurl4-gnutls-dev

Step1: clone source code from github
* $git clone https://github.com/ivan0124/tpm2-tss.git
* $git checkout 92f7adc

Step2: generate `Makefile`
* $cd ~/tpm2-tss
* $./boostrap
* $./configure

Step3: build code
* make

Step4: install binarys
* sudo make install

Step5:
* sudo ldconfig

Step6: verify by running instruction `sudo ./resourcemgr/resourcemgr`, then will see the result like the following 
<pre>
Initializing device TCTI Interface
Initializing Resource Manager
maxActiveSessions = 64
gapMaxValue = 65535
socket created:  0x4
bind to IP address:port:  127.0.0.1:2324
Other CMD server listening to socket:  0x4
socket created:  0x5
bind to IP address:port:  127.0.0.1:2323
TPM CMD server listening to socket:  0x5
Starting SockServer (TPM CMD), socket: 0x5.
Starting SockServer (Other CMD), socket: 0x4.
</pre>