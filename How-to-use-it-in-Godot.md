After adding it to godot and eneabling the plugin go to the LayeredWFC section on the top bar  
<img align="center" src="https://github.com/Stasty-Godot-Projects/WFC-Layered-Model-Godot/assets/56360708/0ae3949b-6d1b-4c7f-80d7-06002bdf8f1a"/>

The menu will pop up.  

There are three sections in the main menu.  
<img align="center" src="https://github.com/Stasty-Godot-Projects/WFC-Layered-Model-Godot/assets/56360708/53379582-b084-4f2e-9dac-4ffdad687e98"/>

To create model or first one need to type the adress of the api if not the message will pop up.  
<img align="center" src="https://github.com/Stasty-Godot-Projects/WFC-Layered-Model-Godot/assets/56360708/70ca6fcb-d7ab-49ce-88f0-303b951d7aff"/> 

Api can be setted up separately or you can use running instance. For more info chceck Api section of the wiki.  

Create WFC Model Menu and Add tiles Menu are simillar to each other:  

1. Create WFC Model Menu  
<img align="center" src="https://github.com/Stasty-Godot-Projects/WFC-Layered-Model-Godot/assets/56360708/b119b6aa-1115-4970-a45e-7af48aa1542e"/>

2.Add Tiles Menu  
<img align="center" src="https://github.com/Stasty-Godot-Projects/WFC-Layered-Model-Godot/assets/56360708/228c06ad-2d9e-4fec-9dc1-79228d931495"/>

Buttons and options:
Tiles: file choosing dialog to png image containing the texture wiith regular size tiles on
Tiles Rules: file choosing dialog that loads json file with WFC configuration to create initial model
Tiles size: for time being the 3 tile sizes are possible: 8, 16, 32
Scene: Option button to get scene from project where tileMap should be inserted  
![SceneCombobox](https://github.com/Stasty-Godot-Projects/WFC-Layered-Model-Godot/assets/56360708/87b14e20-43b9-4829-9d07-54d3f308faa5)  
${{\color{#f5cd79}\textsf{  Warning:\ The\ scene\ name\ is\ also\ used\ as\ name\ of\ resource.\ For\ now\ it\ is crutial\ to\ the\ plugin\ functioning\ and\ will\ be\ changed\ in\ the\ future.\  \}}}\$  
${{\color{#f5cd79}\textsf{  The\ resource\ directory\ initially\ will\ be\ same as\ the\ scene,\ it\ can\ be\ changed.\ \}}}\$  

Creating a model will take time, without the model or during the training, the add tiles option will not work, thowing eroor into the output console.  

 
${{\color{#ee5253}\textsf{  After\ the\ create\ option\ menu\ is\ closed\ it\ is needed\ to\ restart\ godot\ without saving anything\ to\ reload\ cache\ in\ godot\ itself\ \}}}\$

In the selected scene the tilemap is made, you can rename it however you want:
![TileMap](https://github.com/Stasty-Godot-Projects/WFC-Layered-Model-Godot/assets/56360708/d37c3205-54b1-4cbe-8ed0-187f187d837f)
The properties are:  
Resource - You can link your file there, but it will be only use the resource with the same file name  
ResourceUri - If resource above is empty it load file from the set path  
Starting position - The coordinates from tileMap that create anchor for the genration field it is treated as position (0,0)  
Size - Size of the generated field measured in tiles count  
Seed - Seed for the random number generation   
![Argumenty](https://github.com/Stasty-Godot-Projects/WFC-Layered-Model-Godot/assets/56360708/b65969ea-8431-4ba5-8c88-f91d02cb6a99)
  
${{\color{#ee5253}\textsf{  After\ adding\ or\ creating\ the\ model\ the\ tiles\ you\ have\ to\ reselect\ them\ in\ the\ tileset\ panel\ for\ time\ being.\ It\ will\ be\ patched\ in\ the\ future\ as\ futher\ investigation\ is\ needed.\ \}}}\$
![TileSet](https://github.com/Stasty-Godot-Projects/WFC-Layered-Model-Godot/assets/56360708/f4f00fb9-9fd8-460c-9118-fc3679ad5cb5)

Resource and the JSON format can be checked in different section. For now the generation starts on the _Ready function called by engine and don't handle genration errors. Problem of the handling such errors is top priority for future release. 
