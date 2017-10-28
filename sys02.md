# sys-02-windows-license (Enabled)
Check windows is licensed.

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
  Windows is licenced, Port 1688 open to KMS Server {server}
- **WARNING**  
  
- **FAIL**  
  Windows is licenced, Port 1688 not open to KMS Server {server} Windows licence check failed Windows not licensed
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- Check-IsPortOpen
