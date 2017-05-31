# Commands list
---
* Use PowerShell to Find Installed Hotfixes

    `Get-Hotfix`

    `Get-HotFix | where InstalledOn -ge ([datetime]”11/1/2013″)`

---
* Use PowerShell to Find Computer Info

    `Get-ComputerInfo -Property OS*`

    `Get-ComputerInfo -Property OSName*`

---
