
1. Bitlocker on Reboot Error 
    1. Open Powershell in Administrator mode 
        1. <mark>get-tpm </mark>
            
            TPM should be:
        2. TpmPresent: True
        3. TpmReady: True
        4. TpmEnabled: True
      
    2. Make sure you unlock the drive with bitlockerkey: before you enable auto-unlock     
            
    3. 🛠 How to Fix on Affected Devices
        1. You can run this on each device to enable auto-unlock for fixed drives:
        2. powershell
            
            <mark>Enable-BitLockerAutoUnlock -MountPoint "D:"</mark>

