# vmw-06-total-vm-size (Enabled)
Checks to see if the total VM size is less than 1TB.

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
  VM is smaller than 1TB
- **WARNING**  
  VM is larger than 1TB.  Make sure there is an engineering exception in place for this
- **FAIL**  
  
- **MANUAL**  
  
- **NA**  
  Not a virtual machine

***
### Applies To
- Virtual Servers

***
### Required Functions
- Check-IsHyperVGuest
- Check-IsVMwareGuest
