# net-08-management-adapter (Enabled)
Check that a management network adapter exists.  This must always be present on a server and labelled correctly.

***
### Input Values
- **ManagementAdapterNames** - "LIST" - Names or partial names of management network adapters  


#### Example
  `ManagementAdapterNames = @('Management', 'MGMT', 'MGT')`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  Management network adapter found
- **WARNING**  
  
- **FAIL**  
  No management network adapter
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
