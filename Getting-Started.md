

### Getting Started

In this example, we will create a Name variable with selectable options and a variable that disable it when unchecked

1. Create new blueprint
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/995fc47b-cd39-492d-ab19-2ae7c2c67f93)
1. Create variable NameSelector
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/0e14bae8-df77-472e-b6ae-b028d9857330)
1. Create Function GetNames, ensure it has a return value named 'ReturnValue'
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/57830bd9-bcb1-4dfb-8850-9f74fb74049f)

1. Select variable NameSelector and click Add in metadata property
1. Pick GetOptions
1. Enter function name 'GetNames' in metadata value

You now have working value picker

1. Create bool variable MyCondition
1. Select variable NameSelector and click Add in metadata property
1. Select EditCondition
1. Write MyCondition in metadata value
1. Now when you uncheck MyCondition, NameSelector will not be editable
1. Add 