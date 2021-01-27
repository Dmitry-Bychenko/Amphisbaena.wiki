# ActForEach

## Declaration (has overloads)
```c#
public static ChannelReader<T> ActForEach<T>(this ChannelReader<T> reader,
                                                  Action<T, long> action,
                                                  Func<T, long, bool> condition,
                                                  ChannelParallelOptions options)
```
## Example
```c#
```