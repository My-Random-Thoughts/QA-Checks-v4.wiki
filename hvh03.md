# hvh-03-vm-location (Enabled)
Check all virtual machines are running from a non-system drive.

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
  No virtual machines are using the system drive
- **WARNING**  
  
- **FAIL**  
  One or more virtual machines are using the system drive
- **MANUAL**  
  
- **NA**  
  Not a Hyper-V server No virtual machines exist on this host

***
### Applies To
- Hyper-V Host Servers

***
### Required Functions
- Check-NameSpace
