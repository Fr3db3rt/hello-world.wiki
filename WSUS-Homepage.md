# WSUS Homepage

* Troubleshooting Microsoft WSUS

---

1. Verify that KB.... is installed on the WSUS server. 
You can verify this with
* the Powershell command `Get-Hotfix KB...`
2. Check server version at the WSUS console Servername -> Overview -> Connection -> Server Version. 
Make sure the version is 6.3.9600.18394 or later.
3. If the WSUS Administration console is also installed on another server, KBs needs to be installed on the WSUS Administration console as well.

---

4. Install KB... if it's missing.  
Notes: The Windows Update Agent (WUA) on computers that are managed by WSUS server will be automatically upgraded as needed after you apply updates.
5. WSUS must be in a known, good working state.  
If WSUS is configured to synchronize updates from Microsoft Update, make sure that WSUS can synchronize updates.  
And, clients must be able to communicate with the WSUS server.  

