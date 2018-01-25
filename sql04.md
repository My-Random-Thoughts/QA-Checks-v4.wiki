# sql-04-log-backups (Disabled)
Checks that all log backups have completed successfully.  Note: The PowerShell module for SQL (SQLPS) is required for this check.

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
  There are no missing log backups
- **WARNING**  
  
- **FAIL**  
  There are one or more missing log backups
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- SQL Servers

***
### Required Functions
- Check-Software
