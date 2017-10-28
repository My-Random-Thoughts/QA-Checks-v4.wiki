# sys-12-snmp-configuration (Enabled)
Check if SNMP role is install on the server.  If so, ensure the SNMP community strings follow the secure password policy.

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
  SNMP Service installed, but disabled
- **WARNING**  
  SNMP Service installed, no communities configured
- **FAIL**  
  
- **MANUAL**  
  SNMP Service installed, communities listed
- **NA**  
  SNMP Service not installed

***
### Applies To
- All Servers

***
### Required Functions
- None
