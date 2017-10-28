# sec-13-rsa-authentication (Enabled)
If server is Domain Controller or a Terminal Server ensure RSA authentication agent is installed.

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
  RSA agent found
- **WARNING**  
  
- **FAIL**  
  RSA software not found
- **MANUAL**  
  
- **NA**  
  Not a domain controller or terminal services server

***
### Applies To
- Domain Controllers And Terminal Servers

***
### Required Functions
- Check-Software
- Check-IsDomainController
- Check-IsTerminalServer
