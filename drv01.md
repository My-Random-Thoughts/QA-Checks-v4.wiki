# drv-01-system-drive-size (Enabled)
Check the system drive is a minimum size of 50gb for Windows 2008+ servers (some are reporting 49gb).

***
### Input Values
- **MinimumSystemDriveSize** - Minimum size of the system drive|Integer  


#### Example
  `MinimumSystemDriveSize = '49'`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  System drive meets minimum required size
- **WARNING**  
  
- **FAIL**  
  System drive is too small, should be {size}gb
- **MANUAL**  
  Unable to get drive size, please check manually
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
