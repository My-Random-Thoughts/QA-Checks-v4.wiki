# drv-06-san-storage (Enabled)
Where SAN storage is used, ensure multipathing software is installed and Dual Paths are present and functioning.  This only checks that known software is installed.  A manual check must be done to ensure it is configured correctly.

***
### Input Values
- **ProductNames** - "LIST" - List of software to check if installed  


#### Example
  `ProductNames = @('HDLM GUI', 'SANsurfer', 'Emulex FC')`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  
- **WARNING**  
  
- **FAIL**  
  SAN storage software not found, install required
- **MANUAL**  
  {product} found
- **NA**  
  Not a physical machine

***
### Applies To
- Physical Servers

***
### Required Functions
- Check-Software
- Check-IsVMwareGuest
- Check-IsHyperVGuest
