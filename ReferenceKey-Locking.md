The [ReferenceKey](https://github.com/nightowl286/Common/blob/master/src/Common/Locking/ReferenceKey.cs)
is a simple key, its only purpose is to be compared by
[ReferenceEquals](https://learn.microsoft.com/en-us/dotnet/api/system.object.referenceequals).

It also provides a unique ID that is meant to help with debugging.
```csharp
ulong ID { get; }
```

Along with a method that will get the `ID` as a hex-encoded string.
```csharp
string GetID();
```

The id is incremented each time a new reference key is created,
and it is thread safe.