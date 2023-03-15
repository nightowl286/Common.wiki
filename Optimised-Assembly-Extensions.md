The [OptimisedAssemblyExtensions](https://github.com/nightowl286/Common/blob/master/src/Common/Extensions/OptimisedAssemblyExtensions.cs)
class provides extension methods for checking whether an assembly has optimisations enabled.

## Extension Methods
The class currently provides these extension methods:
* [IsOptimised](#IsOptimised)
* [IsInOptimisedAssembly(Type)](#IsInOptimisedAssembly-Type)
* [IsInOptimisedAssembly(MemberInfo)](#IsInOptimisedAssembly-MemberInfo)

***

### IsOptimised
```csharp
bool IsOptimised(this Assembly assembly)
```

This method checks whether the given assembly has optimisations enabled.
It does this by checking the flags on the
[Debuggable](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.debuggableattribute) attribute.

***

### IsInOptimisedAssembly (Type)
```csharp
bool IsInOptimisedAssembly(this Type type)
```

This method checks whether the given type is inside an optimised assembly.

***

### IsInOptimisedAssembly (MemberInfo)
```csharp
bool? IsInOptimisedAssembly(this MemberInfo member)
```

This method checks whether the given member is attached to a type that is in an optimised assembly.

The reason why the return type is *nullable* is that it is possible for a member to be global, as is mentioned in the
[docs](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.memberinfo.declaringtype#remarks)
(in the remarks section).