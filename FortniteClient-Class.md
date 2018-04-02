This class is used as an access point for you to call Fortnite Tracker API. You can set the Fortnite Tracker API Key and also get an Epic user's profile for XBOx, PC, PSN platforms.
# Create Class
## With Api Key
``` 
Profile profile = new FortniteClient("**API KEY**"); 
```
## With ApiKey
```
Profile profile = new FortniteClient();
```
# Set API Key
```
profile.ApiKey = **API KEY**
```
# Get a Player's Fornite Profile
```
profile.GetProfile("pc", "loglt");
```
### On PC
```
profile.GetPcProfile("loglt");
```
### On Xbox Live
```
profile.GetXblProfile("loglt");
```
### On PSN
```
profile.GetPsnProfile("loglt");
```