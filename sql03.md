# sql-03-full-backup (Disabled)
Checks that all full backups have completed successfully.  Note: The PowerShell module for SQL (SQLPS) is required for this check.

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
  There are no missing full backups
- **WARNING**  
  
- **FAIL**  
  There are one or more missing full backups
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- SQL Servers

***
### Required Functions
- Check-Software
