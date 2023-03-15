# Enum Extensions

The [EnumExtensions](https://github.com/nightowl286/Common/blob/master/src/Common/Extensions/EnumExtensions.cs) class
contains some static methods, and some extension methods.

The static methods provide functionality related to an entire enum,
where as the extension methods provide functionality related to specific values.

## Static Methods
The library currently provides these static methods:

### GetValuesAscending
```csharp
object[] GetValuesAscending(Type enumType)

// generic overload of the above method
T[] GetValuesAscending<T>() where T : struct, Enum
```
