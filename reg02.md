# reg-02-timezone (Enabled)
Check that the server time zone is correct.  Default setting is "(GMT) Greenwich Mean Time : Dublin, Edinburgh, Lisbon, London"  For Windows 2003, check is "(UTC) Dublin, Edinburgh, Lisbon, London"

***
### Input Values
- **TimeZoneNames** - "LIST" - Time zone strings to check against.  Different OS versions use different strings.  


#### Example
  `TimeZoneNames = @('(UTC) Dublin, Edinburgh, Lisbon, London', '(GMT) Greenwich Mean Time : Dublin, Edinburgh, Lisbon, London', '(UTC+00:00) Dublin, Edinburgh, Lisbon, London')`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  Server time zone set correctly
- **WARNING**  
  
- **FAIL**  
  Server time zone is incorrect and should be set to {string}
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
