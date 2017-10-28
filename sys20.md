# sys-20-dell-oma-version (Enabled)
Check the state of the Dell OpenManage Administrator service and version

***
### Input Values
- **MinimumVersion** - Minimum installed version number allowed|Decimal  
- **ServiceState** - "Automatic|Manual|Disabled" - Default state of the service  


#### Example
  `MinimumVersion = '8.4'`  
  `ServiceState = 'Disabled'`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  Service state and version are correct
- **WARNING**  
  
- **FAIL**  
  Service state is not correct Installed version is below the minimum set Dell OMA not installed
- **MANUAL**  
  
- **NA**  
  Not a Dell physical server

***
### Applies To
- All Dell Physical Servers

***
### Required Functions
- None
