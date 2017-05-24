# Nano Server

https://docs.microsoft.com/de-de/windows-server/get-started/getting-started-with-nano-server

https://technet.microsoft.com/de-de/sysinternals/cc835722.aspx?f=255&MSPPError=-2147217396

Important!
https://docs.microsoft.com/de-de/windows-server/get-started/system-requirements

Wichtig

Wenn Sie einen virtuellen Computer, der in Bezug auf die Hardware nur die Mindestanforderungen (1 Prozessorkern und 512 MB RAM) unterstützt, erstellen und dann versuchen, diese Version auf dem virtuellen Computer zu installieren, tritt ein Fehler beim Setup auf.
Führen Sie zur Vermeidung dieses Problems eine der folgenden Aktionen aus:
Ordnen Sie dem virtuellen Computer, auf dem diese Version installiert werden soll, mehr als 800 MB RAM zu. Nach dem Setup können Sie die Zuordnung abhängig von der tatsächlichen Serverkonfiguration in 512MB RAM ändern.
Unterbrechen Sie den Startprozess dieser Version auf dem virtuellen Computer mit UMSCHALTTASTE+F10. Erstellen Sie in der geöffneten Eingabeaufforderung mithilfe von %%amp;quot;Diskpart.exe%%amp;quot; eine Installationspartition, und formatieren Sie sie. Führen Sie Wpeutil createpagefile /path=C:\pf.sys aus (vorausgesetzt, Sie haben die Installationspartition %%amp;quot;C:%%amp;quot; erstellt). Schließen Sie die Eingabeaufforderung, und setzen Sie das Setup fort.