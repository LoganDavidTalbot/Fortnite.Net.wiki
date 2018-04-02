This class is used as an access point for you to call Fortnite Tracker API. You can set the Fortnite Tracker API Key and also get an Epic user's profile for XBOx, PC, PSN platforms.
# Create Class
## With Api Key
``` 
FortniteClient client = new FortniteClient("**API KEY**"); 
```
## With ApiKey
```
FortniteClient client = new FortniteClient();
```
# Set API Key
```
client.ApiKey = **API KEY**
```
# Get a Player's Fornite Profile
```
Profile profile = client.GetProfile("pc", "loglt");
```
### On PC
```
Profile profile = client.GetPcProfile("loglt");
```
### On Xbox Live
```
Profile profile = client.GetXblProfile("loglt");
```
### On PSN
```
Profile profile = client.GetPsnProfile("loglt");
```