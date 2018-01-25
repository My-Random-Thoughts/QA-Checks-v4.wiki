# sql-02-sqlagent (Disabled)
Checks that the SQL Server Agent service is up and running.  Note: The PowerShell module for SQL (SQLPS) is required for this check.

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
  SQL Server Agent service is running
- **WARNING**  
  
- **FAIL**  
  SQL Server Agent service is stopped
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- SQL Servers

***
### Required Functions
- Check-Software
