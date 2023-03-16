The [ParameterInfoExtensions](https://github.com/nightowl286/Common/blob/master/src/Common/Extensions/ParameterInfoExtensions.cs)
class currently only contains one extension method.

## Extension Methods
The class currently provides these extension methods:
* [IsNullable](#IsNullable)

*** 

### IsNullable
```csharp
bool IsNullable(this ParameterInfo parameter)
```

This method checks if the given parameter accepts a `null` value.
It does this by:
  1. first checking for the existence of the
  [DisallowNull](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.disallownullattribute)
  attribute.
  2. It then checks if the parameter type is a 
  [Nullable<>](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1) type.
  3. And finally it checks for the existence of the
  [AllowNull](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.allownullattribute)
  attribute.