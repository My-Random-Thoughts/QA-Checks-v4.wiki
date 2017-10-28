# drv-05-shared-folders (Enabled)
Check shared folders to ensure no additional shares are present.  Shared folders should be documented with a designated team specified as the owner.

***
### Input Values
- **IgnoreTheseShares** - "LIST" - List of share names that can be ignored  


#### Example
  `IgnoreTheseShares = @('NETLOGON', 'SYSVOL', 'CertEnroll')`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  No additional shares found
- **WARNING**  
  Shared folders found, check against documentation
- **FAIL**  
  
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
