**BlueprintVariableMetadata**

Marketplace link: 


Exposes variable metadata editing.

All fancy features from C++ to set how your property details behave are now available in blueprints


## Common use cases

- Reorder properties
- Create a dropdown selector for String/Name properties (Works with maps too)
- Create edit conditions
- Hide properties using condition
- Set filtering for Asset/ClassPath properties
- Tag filtering for GameplayTag properties
- Slider and Clamp for Numeric properties in containers



## Property order
Can be used to ensure parent class properties are always on top



## Using GetOptions
Also for GetKeyOptions and GetValueOptions

Binding to function:
- Function must have a single output parameter named 'ReturnValue'
- Output parameter must be an array of String or Name

Binding to a function library
- Only native libraries are supported

## Asset/Class filtering

Enter a class name into the metadata value
- Native class name must be in format /Script/ModuleName.ClassName
- Blueprint classes are allowed, but editor doesn't like them