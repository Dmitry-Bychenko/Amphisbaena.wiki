# Count
Counts items in `ChannelReader`.

## Declaration (has overloads)
```c#
public static async Task<long> Count<T>(this ChannelReader<T> reader,
                                             Func<T, bool> condition,
                                             ChannelParallelOptions options)
```
## Example
```c#
using Amphisbaena;
using Amphisbaena.Linq;

...

int[] data = new int[] {1, 2, 3, 4, 5, 6, 7, 8, 9};

int count = await data
  .ToChannelReader()
  .Count(item => item < 6);
```