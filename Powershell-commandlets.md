# Powershell commandlets

---

# wait for key-press

    Write-Host -NoNewLine 'Press any key to continue...';
    $null = $Host.UI.RawUI.ReadKey('NoEcho,IncludeKeyDown');

---
* test
 + test
+ test
- test

`Write-Host -NoNewLine 'Press any key to continue...';` 
`$null = $Host.UI.RawUI.ReadKey('NoEcho,IncludeKeyDown');` 



