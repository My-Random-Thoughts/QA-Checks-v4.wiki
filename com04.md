# com-04-netbackup-agent-installed (Enabled)
Check NetBackup agent is installed and that the correct port is open to the management server.  Only applies to physical servers, or virtual servers with a list of known software installed.

***
### Input Values
- **ProductName** - Full name of the product to look for  
- **RequiredServerRoles** - "LIST" - List of known software to check if installed  


#### Example
  `ProductName = 'Symantec NetBackup'`  
  `RequiredServerRoles = @('Exchange', 'SQL')`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  NetBackup agent found, Port 1556 open to {server}
- **WARNING**  
  
- **FAIL**  
  NetBackup agent not found Port 1556 not open to {server} NetBackup agent software not found, but this server has {role} installed which requires it NetBackup agent software not found, but this server is a domain controller which requires it
- **MANUAL**  
  Is this server backed up via VADP.?  Manually check vCenter annotations, and look for "NetBackup.VADP: 1"
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- Check-IsDomainController
- Check-IsVMwareGuest
- Check-IsHyperVGuest
- Check-IsPortOpen
- Check-Software
