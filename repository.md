# Unordered list of command samples

* Show Operating System Version and Installation Date  
    `gcim Win32_OperatingSystem | select Version, InstallDate, OSArchitecture`  
or  
    `gcim Win32_OperatingSystem | select Caption,Version,OSArchitecture,InstallDate | fl`

* ...  
    `Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\* |  Select-Object DisplayName, DisplayVersion, Publisher, InstallDate | Format-Table –AutoSize`  
or  
    `Get-ItemProperty HKLM:\Software\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* | Select-Object DisplayName, DisplayVersion, Publisher, InstallDate | Format-Table –AutoSize`  

* Show WLAN Passphrases  
    `netsh.exe wlan show profiles name=’*’ key=clear`  

* Get some BIOS details  
    `Get-WmiObject win32_bios`  
or  
    `Get-WmiObject win32_bios -computername SV-DC`

...
