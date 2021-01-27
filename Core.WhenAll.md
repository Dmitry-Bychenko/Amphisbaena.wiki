# WhenAll
Converts `Task<T>` items within `ChannelReader` into `T`.
## Declaration (has overloads)
```c#
public static ChannelReader<T> WhenAll<T>(this ChannelReader<Task<T>> reader, 
                                               ChannelParallelOptions options)      
```
## Example
```c#
int[] data = Enumerable
  .Range(0, 10000)
  .ToArray();

int[] result = await data
  .ToChannelReader()
  .GroupByAdjacent(item => item % 2)
  .Select(group => group.Reader.Aggregate((s, a) => s + a))
  .WhenAll() // Aggregate returns Task<int>
  .ToArrayAsync();
```