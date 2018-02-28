# tol-12-only-one-server-role (Disabled)
Check that only one server role or feature is installed

***
### Input Values
- **IgnoreTheseRoles** - "LIST" - Additional roles that can be ignored (Use the short name, not the display name)  


#### Example
  `IgnoreTheseRoles = @('')`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  One extra server role or feature installed
- **WARNING**  
  
- **FAIL**  
  One or more extra server roles or features installed
- **MANUAL**  
  
- **NA**  
  No extra server roles or features installed

***
### Applies To
- All Servers

***
### Required Functions
- None
