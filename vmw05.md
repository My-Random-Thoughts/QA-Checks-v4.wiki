# vmw-05-scsi-drive-count (Enabled)
Checks to see if there are are more than 8 drives attached to the same SCSI adapter.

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
  More than 7 drives exist, but on different SCSI adapters
- **WARNING**  
  
- **FAIL**  
  More than 7 drives exist on one SCSI adapter
- **MANUAL**  
  
- **NA**  
  Not a virtual machine There are less than 8 drives attached to server

***
### Applies To
- Virtual Servers

***
### Required Functions
- Check-IsVMwareGuest
