# Summary  

This section is to present inforamtion about the configuration file and the resource object.

***

## JSON Object format

The configuration file has followng format:
```
{
  "SidesDescription": [
	{  
	  "Id": 0,
	  "ReadableName": "string",
	  "Adjacencies": [1, 2, 3]
	}
  ],
  "TilesDescription": [
	{
	  "Id": 0,
	  "Biome": "string",
	  "SideKind": [1, 1, 1, 1],
	  "CornerKind": [1, 1, 4, 1]
	}
  ]
}
```
Where Id's of the TileDescription have to be continous and start from 0 or 1. Biome field has no functionality for now. SidesKind [↑,⟶,↓,⟵] and CornerKind [↖,↗,↘,↙] and adjacencies array have to consits of Id's of SidesDescription objects. The SidesKind [↑,⟶,↓,⟵] and CornerKind [↖,↗,↘,↙] should be restricted to 4 sides as presented. This will be updated to acount for non-square tile shapes in the future.  

## Resources object
```
[Tool]
[GlobalClass, Icon("res://Stats/StatsIcon.svg")]
public partial class WFCTileMapData : Resource
{
	[Export]
	public TilesDescriptionResource[] TilesDescription { get; set; } = null;
	[Export]
	public SidesKind[] SidesDescription { get; set; } = null;
	[Export]
	public SourceData[] SourceData {get; set;}
}
```

The resource object can be changed in the editor, but it will not change the trained model. It is extedned by the source data to calculate proper atlas coordinates to populate the TileMap.