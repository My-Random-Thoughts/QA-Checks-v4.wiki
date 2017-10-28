# acc-09-builtin-group-members-3 (Disabled)
Checks the builtin group memberships to make sure specific users or groups are members.  If there is only one entry in "GroupMembers", then "AllMustExist" will be set to "TRUE".  !nThis is check 3 of 3 that can be used to check different groups.

***
### Input Values
- **AllMustExist** - "True|False" - Do all group members need to exist for a "Pass"  
- **GroupMembers** - "LIST" - Users or groups that should listed as a member  
- **GroupName** - Local group name to check  


#### Example
  `AllMustExist = 'False'`  
  `GroupMembers = @('Domain Admins')`  
  `GroupName = 'Remote Desktop Users'`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  Group membership configured correctly One or more users are members of the selected group
- **WARNING**  
  Invalid group name, or group is empty
- **FAIL**  
  Group membership is not correct
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
