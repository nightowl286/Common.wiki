The [TypeExtensions](https://github.com/nightowl286/Common/blob/master/src/Common/Extensions/TypeExtensions.cs)
class provides extension methods for the
[Type](https://learn.microsoft.com/en-us/dotnet/api/system.type) type.

## Extension Methods
The class currently provides these extension methods:
* [IsNullable](#IsNullable)
* [ImplementsOpenInterface](#ImplementsOpenInterface)
* [CanCreateInstance](#CanCreateInstance)
* [IsSubclassOfDefinition](#IsSubclassOfDefinition)
* [GetOpenInterfaceImplementations](#GetOpenInterfaceImplementations)

***

### IsNullable
```csharp
bool IsNullable(this Type type)
```
This method checks whether the given type is *nullable*.

Currently this only checks whether the type is a 
[Nullable<>](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1) type.

***

### ImplementsOpenInterface
```csharp
bool ImplementsOpenInterface(this Type type, Type openInterface)
```
This method simply checks whether the given type has any implementations of the given open interface.
(see [GetOpenInterfaceImplementations](#GetOpenInterfaceImplementations))

***

### CanCreateInstance
```csharp
 bool CanCreateInstance(this Type type, bool ignoreTypeDefinition)
```
This method checks whether an instance of the given type can be instantiated.

The `ignoreTypeDefinition` value controls whether types that are 
[generic type definitions](https://learn.microsoft.com/en-us/dotnet/api/system.type.isgenerictypedefinition)
should be allowed.

Please note that this does not check for parameterless constructors, 
it only checks if an instance of the type can be created,
and not *how* it can be created.
***

### IsSubclassOfDefinition
```csharp
bool IsSubclassOfDefinition(this Type type, Type genericDefinition, out Type? constructedGeneric)
```
This method checks whether the given `type` inherits the given generic definition.
It also outputs the constructed version of that generic.

#### Example
```csharp
class Foo<T> {}
class Bar : Foo<int> {}

// Usage
Type genericDefinition = typeof(Foo<>);
Type type = typeof(Bar);
bool result = type.IsSubclassOfDefinition(genericDefinition, out Type? constructedGeneric);

// Results
result == true;
constructedGeneric == typeof(Foo<int>);
```

#### Remarks
You should keep in mind that this only works when checking for derived classes, 
**not** when checking for implemented interfaces. For that you should use 
[GetOpenInterfaceImplementations](#GetOpenInterfaceImplementations).
***

### GetOpenInterfaceImplementations
```csharp
IEnumerable<Type> GetOpenInterfaceImplementations(this Type type, Type openInterface)
```
This methods will check the given type and get all the implementations of the `openInterface`.

#### Example
```csharp
interface IFoo<T> {}
class Bar : IFoo<int>, IFoo<uint> {}

// Usage
Type openInterface = typeof(IFoo<>);
Type type = typeof(Bar);
IEnumerable<Type> implementations = type.GetOpenInterfaceImplementations(openInterface);

// Results stored in `implementations`:
typeof(IFoo<int>);
typeof(IFoo<uint>);
```

#### Remarks
The ordering of the returned implementations may differ depending on the .NET framework,
more information can be seen on the remarks section of this
[documentation page](https://learn.microsoft.com/en-us/dotnet/api/system.type.getinterfaces#remarks).

***