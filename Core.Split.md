# Split
Splits `ChannelReader` into several separate readers

## Declaration (has overloads)
```c#
public static ChannelReader<T>[] Split<T>(this ChannelReader<T> source,
                                               ChannelParallelOptions options)
```
## Example
```c#
using Amphisbaena;
using Amphisbaena.Linq;

...

int[] data = Enumerable
  .Range(1, 120)
  .ToArray();

int total = 0;

var channels = data
  .ToChannelReader()
  .Split(new ChannelParallelOptions());

Task<int>[] sums = channels
  .Select(channel => channel.Aggregate((s, a) => s + a))
  .ToArray();

await Task.WhenAll(sums);

foreach (var t in sums)
  total += await t;
```