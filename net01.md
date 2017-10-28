# net-01-ipv6-status (Enabled)
Check the global IPv6 setting and of status of each NIC.

***
### Input Values
- **IPv6State** - "Enabled|Disabled" - State of the IPv6 protocol for each network adapter  


#### Example
  `IPv6State = 'Disabled'`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  D:IPv6 setting disabled globally E:IPv6 setting enabled globally, all NICs enabled
- **WARNING**  
  D:IPv6 setting enabled globally, all NICs disabled
- **FAIL**  
  D:IPv6 setting enabled globally, one or more NICs enabled E:IPv6 setting enabled globally, one or more NICs disabled E:IPv6 setting disabled globally
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
