# ToBatch
Organize items in `ChannelReader` into batches (arrays).

## Declaration (has overloads)
```c#
public static ChannelReader<T[]> ToBatch<T>(this ChannelReader<T> reader,
                                                 Func<ICollection<T>, T, long, bool> addToBatch,
                                                 ChannelParallelOptions options)
```
## Example
```c#
using Amphisbaena;
using Amphisbaena.Linq;

...

int[] data = new int[] {1, 2, 3, 4, 5, 6, 7, 8, 9};

var batches = await data
  .ToChannelReader()
  .ToBatch((batch, index) => batch.Count < 4)
  .ToArrayAsync();
```