# sec-14-firewall-rules (Enabled)
Checks to see if there are any additional firewall rules, and warns if there are any.  This ignores all default pre-configured rules

***
### Input Values
- **IgnoreTheseFirewallAppRules** - "LIST" - Known firewall rules to ignore  


#### Example
  `IgnoreTheseFirewallAppRules = ('MSExchange', 'Microsoft', 'McAfee', 'macmnsvc', 'System Center', 'nbwin', 'Java', 'Firefox', 'Chrome')`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  No additional firewall rules exist
- **WARNING**  
  One or more additional firewall rules exist, check they are required
- **FAIL**  
  
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
