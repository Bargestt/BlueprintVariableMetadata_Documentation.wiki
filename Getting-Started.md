### Create value picker

1. Create new blueprint
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/995fc47b-cd39-492d-ab19-2ae7c2c67f93)
1. Create variable NameSelector
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/0e14bae8-df77-472e-b6ae-b028d9857330)
1. Create Function GetNames, ensure it has a return value named 'ReturnValue'
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/57830bd9-bcb1-4dfb-8850-9f74fb74049f)

1. Select variable NameSelector and click Add in metadata property, then pick GetOptions
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/c76b8b6a-9eeb-4fea-8681-7c40a50e5e67)
1. Enter function name 'GetNames' in metadata value
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/a5c8e261-2d0e-4d7c-8af9-474324593685)
You now have working value picker
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/08218071-57e8-438a-9c14-08aca0004b09)

### Create condition

1. Create bool variable MyCondition
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/1003a41e-8411-4030-b036-9cc34926c5ce)
1. Select variable NameSelector and Add EditCondition metadata
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/3d0da7d9-f401-40df-b7fe-4f7cfaceba93)
1. Write MyCondition in metadata value
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/1a55e9ba-c175-47f7-805c-86486c07e882)
1. Now when you uncheck MyCondition, NameSelector will not be editable
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/62590a7b-ab03-4470-b0fc-60ddddf0dcd3)
1. Select MyCondtion variable and then add InlineEditConditionToggle metadata
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/5b909e11-6766-49a0-9957-90aebe2008b7)
Now checkbox is inlined with NameSelector
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/1261b223-8ce8-477b-8471-2e96ba8c2d52)

### Create function condition
1. Create function named 'CanEditVector'
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/8cede765-cb07-4ac5-ad52-575dca81fe18)
1. Create vector variable named 'MyVector'
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/2e6fdca2-cf26-46f9-9ace-d156053f90be)
1. Add metadata EditCondtion and set value to 'CanEditVector'
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/e3ba20eb-5dce-486e-9d14-0fe76eb8c7d7)

Now vector will be editable when function returns true only
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/511cdf0b-b79c-4f19-a5d2-60cdf1ae8f44)
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/55f095ce-9fa5-479f-9ecb-238a4571fab5)


### Condition expression
1. Create Integer variable 'MyInteger'
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/a9d0b1d6-6360-4175-9a12-aee65f3662df)
1. Remove 'InlineEditConditionToggle' from MyCondition
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/6bb92bd0-84e1-481d-a127-0be3dcb7e8a0)
1. Select 'NameSelector' variable and changed EditConditon to 'MyCondition == true && MyInteger == 1'
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/d4067559-5a5b-4c48-ae08-780634d6a06f)
Now picker is editable when the condition is succeeds
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/4bd75655-0727-4f8b-96b0-625e687752b8)
![image](https://github.com/Bargestt/BlueprintVariableMetadata_Documentation/assets/13734283/4802e898-6832-4de5-9f82-9f3aaf586855)




