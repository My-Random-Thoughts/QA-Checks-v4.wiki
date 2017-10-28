# com-07-sentinel-agent-installed (Skip)
Check sentinel monitoring agent is installed, and that the correct port is open to the management server.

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
  Sentinel agent found, port {port} open to {server}
- **WARNING**  
  
- **FAIL**  
  Sentinel agent found, port {port} not open to {server} Sentinel agent not found, install required
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- Check-Software
- Check-IsPortOpen
