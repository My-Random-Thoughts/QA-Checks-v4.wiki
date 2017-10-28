# vmw-02-time-sync (Enabled)
Check that VMware Host Time Sync is disabled.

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
  VMware tools time sync is disabled
- **WARNING**  
  
- **FAIL**  
  VMware tools time sync is enabled
- **MANUAL**  
  Unable to check the VMware time sync status
- **NA**  
  Not a virtual machine

***
### Applies To
- Virtual Servers

***
### Required Functions
- Check-IsVMwareGuest
