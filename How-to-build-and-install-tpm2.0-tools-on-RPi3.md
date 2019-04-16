Step0: in the `RPi3`, run this instruction to install tools and library
* install TPM2.0-TSS -> [[How to build and install TPM2.0-TSS on RPi3]]

Step1: clone source code from github
* $ git clone https://github.com/ivan0124/tpm2-tools.git
* $ cd tpm2-tools/
* $ git checkout ee62e78

Step2: config and generate Makefile
* $ ./boostrap
* $ ./configure

Step3: build code
* $ make

Step4: install all binarys
* $ sudo make install

Step5: add the following instruction in `/etc/rc.local` for auto running `resourcemgr` when device boot
* $ nohup sudo resourcemgr &

Step6: verify by running instruction `tpm2_listpcrs`
* $ tpm2_listpcrs
<pre>
Bank/Algorithm: TPM_ALG_SHA1(0x0004)
PCR_00: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
PCR_01: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
PCR_02: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
PCR_03: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
PCR_04: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
PCR_05: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
PCR_06: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
PCR_07: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
PCR_08: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
PCR_09: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 0
</pre>