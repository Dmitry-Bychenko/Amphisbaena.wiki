# ToHashSetAsync
Convert `ChannelReader` to HashSet.

## Declaration (has overloads)
```c#
public static async Task<HashSet<T>> ToHashSet<T>(this ChannelReader<T> reader,
                                                       IEqualityComparer<T> comparer,
                                                       ChannelParallelOptions options)
```
## Example
```c#
using Amphisbaena;
using Amphisbaena.Linq;

...

int[] data = new int[] {1, 2, 3, 4, 5, 6, 7, 8, 9};

var items = await data
  .ToChannelReader()
  .ToHashSetAsync();
```