# Standard-definitions
---
* By Default Scripts Do Not Halt on Errors

Especially if a script is looping through a large collection of objects, like all the users in your domain, an error can cause a seemingly endless stream of error messages. By default PowerShell outputs a message for any errors raised, but continues to run the script. In some cases this behavior can even be dangerous, or at least produce confusing results. I use a Trap statement to change this behavior, so the script halts when the first error is raised. This makes it easier for me to troubleshoot. The statement I use is:  

    Trap {"Error: $_"; Break;}
---
* StrictMode is Not the Default

Some syntax errors produce unexpected results in PowerShell but do not raise an error unless you set StrictMode. At the start of a PowerShell script you can use the following command:  

    Set-StrictMode -Version latest

The Version parameter can be assigned the values 1.0, 2.0 or latest. However, Set-StrictMode and Get-StrictMode are not suppprted in PowerShell V1. For details check the help by entering the following at a PowerShell prompt:  

    Get-Help Set-StrictMode -detailed
---
