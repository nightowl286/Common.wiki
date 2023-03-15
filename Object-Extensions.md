The [ObjectExtensions](https://github.com/nightowl286/Common/blob/master/src/Common/Extensions/ObjectExtensions.cs)
class currently only contains one extension method.

## Extension Methods
The class currently provides these extension methods:
* [TryDispose](#TryDispose)

*** 

### TryDispose
```csharp
void TryDispose(this object instance)
```
This method will simply dispose the given instance, *if* that instance implements the
[IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable) interface.

Support for the [IAsyncDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.iasyncdisposable)
interface might be added at a later point.