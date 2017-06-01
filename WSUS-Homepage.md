# WSUS Homepage

* Troubleshooting Microsoft WSUS

---

1. Verify that KB2734608 is installed on the WSUS server. 
You can verify this with
* the Powershell command `Get-Hotfix KB2734608`
* looking at the server version at the WSUS console Servername -> Overview -> Connection -> Server Version. 

Make sure the version is 3.2.7600.256 or later.

When the Software Update Point is installed on a remote site system server, the WSUS Administration console must be installed on the site server. If using WSUS 3.0 SP2, KB2734608 needs to be installed on the WSUS Administration console as well.

---

