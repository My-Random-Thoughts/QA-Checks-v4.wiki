# tol-01-mcafee-antivirus-installed (Enabled)
Check that McAfee anti-virus is installed and virus definitions are up to date.

***
### Input Values
- **MaximumDATAgeAllowed** - Maximum number of days that DATs are allowed to be out of date|Integer  
- **ProductName** - Full name of the McAfee product  
- **ProductVersion** - Current version of the product that you are using|Decimal  


#### Example
  `MaximumDATAgeAllowed = '7'`  
  `ProductName = 'McAfee VirusScan Enterprise'`  
  `ProductVersion = '8.8'`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  McAfee product found, DATs are OK Access Protection is installed and running
- **WARNING**  
  
- **FAIL**  
  McAfee product found, but wrong version, McAfee product not found, install required Access Protection is not installed or enabled DATs are not up-to-date No DAT version found
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- Check-Software
