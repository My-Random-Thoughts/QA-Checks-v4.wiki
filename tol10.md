# tol-10-software-installed (Skip)
Check to see if a list of software title are installed.

***
### Input Values
- **ProductName** - "LIST" - List of product names to check for.  Name should be the string found in install programs list (Add/Remove Programs / Programs And Features).  
- **AllMustExist** - "True|False" - Should all entries exist for a Pass.?  


#### Example
  `ProductName = @('')`  
  `AllMustExist = 'True'`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  All product titles were found One or more product titles were found
- **WARNING**  
  
- **FAIL**  
  One or more product titles were not found
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- Check-Software
