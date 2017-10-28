# reg-01-local-time (Enabled)
Check that the server time is correct.  If a valid source is used, the time is also checked against that source.  Maximum time difference allowed is 10 seconds, any longer and the check fails.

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
  Time source is set to a remote server, and is synchronised correctly
- **WARNING**  
  
- **FAIL**  
  Time source is set to a remote server, and is not synchronised correctly Time source is not set Time source is not set correctly Error getting required information
- **MANUAL**  
  Not a supported operating system for this check
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
