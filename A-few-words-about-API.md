# Calling API from code  
  
Refit is used from Godot to manage the API calls using the URL provided in the main menu.  
  
# API  
  
Api is REST C# API, but the model itself is created by python code. You have to have `ModuleClassifier.py` in active Python folder at the start of the API working for it to use the module. The module is utilizied by Python.Net, but in future it will be replaced by Sci# library.  
  
## Methods
  
### AddImageForTheModel
  
`api/Model/AddImageForTheModel`   
  
Loads image temporarly to avoid Refit restrictions. The image is freed after CreateModel endpoint is called.  
  
Input Parameters:  
  
Form:  
file - Image in byte[] form  
  
### CreateModel
  
`api/Model/CreateModel`   
  
Creates and saves model for the tileMap to use, for now API is bound to one model at the time.  
  
Input Parameters:  
  
Body:  
tileDescriptions - tileDescription part of configuration file as sorted array of SidesKind and CornerKind and SizeOfOneTileSide  

### GetIsModelTrainedNow
  
`api/Model/GetIsModelTrainedNow`   
  
Return ture if Model is during training.  
  
Returns: 

Bool   

### Recognize
  
`api/Model/Recognize/{tileSize}`   
  
Returns predicted classes.  
  
Returns: 

Array of predicted objects with SidesKind and CornerKind per Tile.  
  
Input Parameters:  
  
URL:  
TileSize - size of single size
  
Form:  
file - Image in byte[] form