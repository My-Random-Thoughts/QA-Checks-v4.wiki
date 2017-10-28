# drv-04-cd-dvd-drive (Enabled)
If a CD/DVD drive is present on the server confirm it is configured as "R:".

***
### Input Values
- **DVDDriveLetter** - Drive letter of the CD/DVD drive  


#### Example
  `DVDDriveLetter = 'R:'`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  CD/DVD drive set correctly
- **WARNING**  
  
- **FAIL**  
  CD/DVD drive found, but not configured as {letter}
- **MANUAL**  
  
- **NA**  
  No CD/DVD drives found

***
### Applies To
- All Servers

***
### Required Functions
- None
