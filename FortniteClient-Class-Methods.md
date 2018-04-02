# Create Class
## With ApiKey
``` 
Profile profile = new FortniteClient("e8d674c2-b990-47e9-82ee-6156cb5a69e8"); 
```
## With ApiKey
```
Profile profile = new FortniteClient();
```
# Add Token
profile.ApiKey

# Get a Player's Fornite Profile
```
profile.GetProfile("pc", "loglt");
```
## On PC
```
profile.GetPcProfile("loglt");
```
## On Xbox Live
```
profile.GetXblProfile("loglt");
```
## On PSN
```
profile.GetPsnProfile("loglt");
```