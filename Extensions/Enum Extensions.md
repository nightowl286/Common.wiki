# Enum Extensions

The [EnumExtensions](https://github.com/nightowl286/Common/blob/master/src/Common/Extensions/EnumExtensions.cs) class
contains some static methods (functions), and some extension methods.

The static methods provide functionality related to an entire enum,
whereas the extension methods provide functionality related to a specific value.

## Static Methods
The class currently provides these functions:
* [GetValuesAscending](#GetValuesAscending)

***

### GetValuesAscending
```csharp
object[] GetValuesAscending(Type enumType)

// generic overload of the above method
T[] GetValuesAscending<T>() where T : struct, Enum
```

This function will get all the *defined* values in the enum and return them in the
ascending order, based on their numerical value. 

The reason for this is that the values returned by 
[Enum.GetValues](https://learn.microsoft.com/en-us/dotnet/api/system.enum.getvalues)
are sorted by their binary value (as noted in the remarks section of the page), which will use
the unsigned representation of the value.

#### Example
```csharp
enum Foo
{
    A = 5,
    B = 2,
    C = -2
}

// result of: Enum.Values
B, A, C

// result of: SplitValuesAscending
C, B, A
```

***

## Extension Methods
The class currently provides these extension methods:
* [SplitValuesAscending](#SplitValuesAscending)
* [CombineFlags](#CombineFlags)

***

### SplitValuesAscending
```csharp
IEnumerable<T> SplitValuesAscending<T>(this T flags) where T : struct, Enum
```

This method will split the given `flags` value into the defined enum flags that make it up,
while maintaining the ascending order of the defined enum values.

#### Example
```csharp
[Flags]
enum SomeFlags
{
    A = 1,
    B = 2,
    C = 4
}

SomeFlags value = SomeFlags.A | SomeFlags.C;
// Result of: SplitValuesAscending
A, C

```

***

### CombineFlags
```csharp
T CombineFlags<T>(this IEnumerable<T> values) where T : struct, Enum
```

This method will combine the given individual values into a single flag.