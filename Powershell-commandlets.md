# Powershell commandlets

---

* **wait for key-press**
#
    Read-Host -Prompt "Press Enter to continue"

or

    cmd /c pause | out-null

or

    Write-Host "Press any key to continue..."
    [void][System.Console]::ReadKey($true)


---
