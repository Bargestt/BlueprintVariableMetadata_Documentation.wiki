
Metadata allows the filtering of assets by asset tags. Most commonly used with data tables
Structures must be

You can filter data assets by DataRegistry tags
- Meta Key: **RequiredAssetDataTags** 
- Meta Value:
  - For Native struct: **RowStructure=/Script/ModuleName.StructureName**
  - For Blueprint struct: **RowStructure=/Game/PathTo/StructureName.StructureName**

![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/055c9c3f-2138-4c6c-9761-4bf852886ff0)
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/16d3126e-39de-4034-a436-0b2b38e3fc45)



When using the structure **DataTableRowHandle** you can use this method to filter tables

- Meta Key: **RowType** 
- Meta Value:
  - For Native struct: **/Script/ModuleName.StructureName**
  - For Blueprint struct: **StructureName** or **StructureName.StructureName**

![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/e3012d8f-aeb9-47fe-a80d-d61b4d156cee)
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/6c4fd713-696f-47bb-939b-4a9cdb92e9ec)





