# hvh-06-generation-type (Enabled)
Check that all Windows 2012+ virtual machines are built as generation 2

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
  All virtual machines are the correct generation type
- **WARNING**  
  
- **FAIL**  
  One or more Windows 2012+ virtual machines are not set as generation 2
- **MANUAL**  
  
- **NA**  
  Not a Hyper-V server No virtual machines exist on this host

***
### Applies To
- Hyper-V Host Servers

***
### Required Functions
- Check-NameSpace
