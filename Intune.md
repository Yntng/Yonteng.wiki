
1. Bitlocker on Reboot Error 
    1. Open Powershell in Administrator mode 
        1. get-tpm 
            
            TPM should be:
        2. TpmPresent: True
        3. TpmReady: True
        4. TpmEnabled: True
            
            
    2. 🛠 How to Fix on Affected Devices
        1. You can run this on each device to enable auto-unlock for fixed drives:
        2. powershell
            
            Enable-BitLockerAutoUnlock -MountPoint "D:"

