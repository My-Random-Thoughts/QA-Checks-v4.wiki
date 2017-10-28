# vmw-01-tools-version (Enabled)
Check that the latest VMware tools or Microsoft integration services are installed.

***
### Input Values
- **None**

#### Example
`None`

### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  VMware tools are up to date
- **WARNING**  
  
- **FAIL**  
  Integration services not installed VMware tools can be upgraded
- **MANUAL**  
  Integration services found Unable to check the VMware Tools upgrade status
- **NA**  
  Not a virtual machine

***
### Applies To
- Virtual Servers

***
### Required Functions
- Check-IsHyperVGuest
- Check-IsVMwareGuest
