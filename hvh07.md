# hvh-07-vhdx-disks (Enabled)
Check all virtual machines are using VHDX disks if the host is Windows 2012 or above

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
  All virtual machines are using VHDX disks
- **WARNING**  
  
- **FAIL**  
  One or more virtual machines are not using VHDX disks
- **MANUAL**  
  
- **NA**  
  Not a Hyper-V server No virtual machines exist on this host

***
### Applies To
- Hyper-V Host Servers

***
### Required Functions
- Check-NameSpace
