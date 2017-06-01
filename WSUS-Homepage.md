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

2. a) Install KB2734608 if it's missing.  
[https://support.microsoft.com/en-us/help/2734608/an-update-for-windows-server-update-services-3.0-service-pack-2-is-available-kb2734608](https://support.microsoft.com/en-us/help/2734608/an-update-for-windows-server-update-services-3.0-service-pack-2-is-available-kb2734608)

Notes
Update 2720211 is included in this update and strengthens the WSUS communication channels.
The Windows Update Agent (WUA) on computers that are managed by this WSUS server will be automatically upgraded as needed after you apply this update. 
WSUS must be in a known, good working state for this update to work. If WSUS is configured to synchronize updates from Microsoft Update, make sure that WSUS can synchronize updates. And, clients must be able to communicate with the WSUS server. 