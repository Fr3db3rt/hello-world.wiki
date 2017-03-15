# PowerShell colors

***

* The settings are found in  
    `$host.privatedata`  

    `PS C:\Windows\system32> $host.privatedata  `
    
    `ErrorForegroundColor    : Red`  
    `ErrorBackgroundColor    : Black`  
    `WarningForegroundColor  : Yellow`  
    `WarningBackgroundColor  : Black`  
    `DebugForegroundColor    : Yellow`  
    `DebugBackgroundColor    : Black`  
    `VerboseForegroundColor  : Yellow`  
    `VerboseBackgroundColor  : Black`  
    `ProgressForegroundColor : Yellow`  
    `ProgressBackgroundColor : DarkCyan`  



***

* To change, all you need to do is assign a new value:

    `$host.PrivateData.ErrorBackgroundColor = "DarkCyan"`  
    `$host.PrivateData.ErrorForegroundColor = "Yellow"`  


***

* If you want to change other color schemes for the Verbose or Warning streams, then feel free to experiment.  
* If you want to change the console foreground or background color, then those values are found in  
    `$host.ui.rawui`


***

* Examoles:  

    `[console]::BackgroundColor = "darkblue"`  
    `[console]::ForegroundColor = "gray"`  

    `$host.PrivateData.ErrorForegroundColor = "Red"`  
    `$host.PrivateData.ErrorBackgroundColor = "Black"`  
    `$host.PrivateData.WarningForegroundColor = "Yellow"`  
    `$host.PrivateData.WarningBackgroundColor = "Black"`  
    `$host.PrivateData.VerboseForegroundColor = "Yellow"`  




