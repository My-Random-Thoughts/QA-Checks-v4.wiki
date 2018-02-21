# tol-06-wsus-server (Enabled)
Check that a WSUS server has been specified and that the correct port is open to the management server.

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
  WSUS server configured, port {port} open to {server}
- **WARNING**  
  
- **FAIL**  
  WSUS server configured, port {port} not open to {server} WSUS server has not been configured
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- Check-IsPortOpen
