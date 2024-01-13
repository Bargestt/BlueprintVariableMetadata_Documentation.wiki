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


## Edit Condition
Fill metadata value with condition expression
- Supports Bool, Numeric, Enum properties
- Supports bool functions
  - Must have a single return parameter named 'ReturnValue'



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
- Blueprint classes are allowed, but the editor doesn't like them

## Widget binding
Bind variable to Widget or Animation created in child class

1. Create a variable of the desired widget class
1. Set BindWidget or BindWidgetOptional
1. Child UserWidget classes will automatically fill this variable with a widget from WidgetTree

## Tag categories
Enter parent tag names separated by commas to filter tag picker options to those tags

## Force inline keys
Allows Maps to display key headers like with simple types.
Might be problematic with some type customizations, use with caution


## Title property
- Works with C++ structs only
- Use formatting: "SomeText: {PropName}" or "PropName"



