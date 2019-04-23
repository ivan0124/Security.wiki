**Step0**: download the scripts
* $ git clone https://github.com/ivan0124/Security.git
* $ cd Security/IFX_TPM20_Test_scripts/usage_RSA_Enc_Dec
* Reference: https://www.mankier.com/package/tpm2-tools

**Step1**: clear TPM2.0 `ownership`, `endorsement`, `lockout` password
* $ [cmd_forceClear_TPM.sh](https://github.com/ivan0124/Security/blob/master/IFX_TPM20_Test_scripts/usage_RSA_Enc_Dec/cmd_forceClear_TPM.sh)

**Step2**: set TPM2.0 `ownership`, `endorsement`, `lockout` password
* $ [setup_TPM.sh](https://github.com/ivan0124/Security/blob/master/IFX_TPM20_Test_scripts/usage_RSA_Enc_Dec/setup_TPM.sh)

**Step3**: clear old test files
* $ [step1_clean_files.sh](https://github.com/ivan0124/Security/blob/master/IFX_TPM20_Test_scripts/usage_RSA_Enc_Dec/step1_clean_files.sh)

**Step4**: create RSA key on TPM2.0
* $ [step2_RSA_Create_Keys.sh](https://github.com/ivan0124/Security/blob/master/IFX_TPM20_Test_scripts/usage_RSA_Enc_Dec/step2_RSA_Create_Keys.sh)

**Step5**: encrypt with TPM2.0 RSA key
* $ [step3_RSA_encrypt_files.sh](https://github.com/ivan0124/Security/blob/master/IFX_TPM20_Test_scripts/usage_RSA_Enc_Dec/step3_RSA_encrypt_files.sh)

**Step6**: decrypt with TPM2.0 RSA key
* $ [step4_RSA_decrypt_files.sh](https://github.com/ivan0124/Security/blob/master/IFX_TPM20_Test_scripts/usage_RSA_Enc_Dec/step4_RSA_decrypt_files.sh)