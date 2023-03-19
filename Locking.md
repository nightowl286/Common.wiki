When programming, you might sometimes have the need to allow for a class/instance
to be externally "locked" by something.

Often times this will be accomplished by doing something like this:

```csharp
class Lockable
{
    private object? _lockKey;

    public bool TryLock(out object? key)
    {
        if (_lockKey is null)
        {
            _lockKey = new object();
            key = _lockKey;

            return true;
        }

        key = null;
        return false;
    }

    public bool TryUnlock(object key)
    {
        if (_lockKey is null)
            return true;

        if (ReferenceEquals(_lockKey, key))
        {
            _lockKey = null;
            return true;
        }

        return false;
    }
}
```

Is there anything wrong with this approach? No. It is perfectly fine and would be
the simplest approach that works for most scenarios.

However once you think about the usage, you can see some potential issues.
As the key is simply just an [object](https://learn.microsoft.com/en-us/dotnet/api/system.object),
it's purpose might not be quite clear when its surrounded by other fields/variables.

For this purpose, different types of keys will be added in the
[locking](https://github.com/nightowl286/Common/tree/master/src/Common/Locking) namespace.

## Currently implemented keys
* [ReferenceKey](ReferenceKey-Locking)

## Remarks

Please keep in mind that this form of locking is not meant for security, and can be easily
broken with the use of [reflection](https://learn.microsoft.com/en-us/dotnet/framework/reflection-and-codedom/reflection).
