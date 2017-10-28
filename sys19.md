# sys-19-hp-smh-version (Enabled)
Check the state of the HPe System Management Homepage service and version

***
### Input Values
- **MinimumVersion** - Minimum installed version number allowed|Decimal  
- **ServiceState** - "Automatic|Manual|Disabled" - Default state of the service  


#### Example
  `MinimumVersion = '7.6'`  
  `ServiceState = 'Disabled'`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  Service state and version are correct
- **WARNING**  
  
- **FAIL**  
  Service state is not correct Installed version is below the minimum set HPe SMH not installed
- **MANUAL**  
  
- **NA**  
  Not a HPe physical server

***
### Applies To
- All HPe Physical Servers

***
### Required Functions
- None
