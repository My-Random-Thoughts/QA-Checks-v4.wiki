# tol-09-trend-antivirus-installed (Enabled)
Check that Trend anti-virus is installed and virus definitions are up to date.

***
### Input Values
- **MaximumDATAgeAllowed** - Maximum number of days that DATs are allowed to be out of date|Integer  
- **ProductName** - Full name of the Trend product  
- **ProductVersion** - Current version of the product that you are using|Decimal  
- **DATPathLocation** - Full path location of the DAT location|File  


#### Example
  `MaximumDATAgeAllowed = '7'`  
  `ProductName = 'Trend Micro OfficeScan Client'`  
  `ProductVersion = '10.6'`  
  `DATPathLocation = 'C:\Program Files (x86)\Trend Micro\OfficeScan Client\'`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  Trend product found, DATs are OK
- **WARNING**  
  
- **FAIL**  
  Trend product not found, install required DATs are not up-to-date No DAT version found
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- Check-Software
