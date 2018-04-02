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