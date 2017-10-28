# net-12-fileprint-services (Enabled)
Check that File And Print Services has been disabled on all adapters, except for those specified.

***
### Input Values
- **IgnoreTheseAdapters** - "LIST" - Names or partial names of network adapters to ignore  


#### Example
  `IgnoreTheseAdapters = @('Production', 'PROD', 'PRD')`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  File And Print Services are disabled correctly
- **WARNING**  
  
- **FAIL**  
  File And Print Services are enabled
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
