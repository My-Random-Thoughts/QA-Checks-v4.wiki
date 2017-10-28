# sys-07-devices-status (Enabled)
Checks Device Manager to ensure there are no unknown devices, conflicts or errors.

***
### Input Values
- **IgnoreTheseDeviceNames** - "LIST" - Known devices that can be ignored  


#### Example
  `IgnoreTheseDeviceNames = ('')`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  No disabled devices or device errors found
- **WARNING**  
  Disabled devices found
- **FAIL**  
  Device errors found
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
