# tol-03-sccm-installed (Enabled)
Check relevant SCCM agent process is running, and that the correct port is open to the management server.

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
  SCCM agent found, port {port} open to {server}
- **WARNING**  
  
- **FAIL**  
  SCCM agent found, agent not configured with port and/or servername SCCM agent found, port {port} not open to {server} SCCM agent not found, install required
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- Check-IsPortOpen
