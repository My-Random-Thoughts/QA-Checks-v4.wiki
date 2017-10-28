# vmw-03-nic-type (Enabled)
Check all virtual servers have network cards that are configured as VMXNET3.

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
  All active NICS configured correctly
- **WARNING**  
  
- **FAIL**  
  No network adapters found One or more active NICs were found not to be VMXNET3
- **MANUAL**  
  
- **NA**  
  Not a virtual machine

***
### Applies To
- Virtual Servers

***
### Required Functions
- Check-IsVMwareGuest
