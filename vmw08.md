# vmw-08-failover-clustering (Disabled)
Check that Failover Clustering is not be installed on virtual servers.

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
  Failover clustering is not installed
- **WARNING**  
  
- **FAIL**  
  Failover clustering is installed
- **MANUAL**  
  
- **NA**  
  Not a virtual server

***
### Applies To
- Virtual Servers

***
### Required Functions
- Check-IsHyperVGuest
- Check-IsVMwareGuest
