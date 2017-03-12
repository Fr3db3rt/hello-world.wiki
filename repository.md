# Unordered list of command samples

* Show Operating System Version and Installation Date  
    `gcim Win32_OperatingSystem | select Version, InstallDate, OSArchitecture`  
or  
    `gcim Win32_OperatingSystem | select Caption,Version,OSArchitecture,InstallDate | fl`

...
