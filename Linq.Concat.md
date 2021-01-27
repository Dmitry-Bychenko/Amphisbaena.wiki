# Concat
Concats `ChannelReader` with other `ChannelReader`s or ``IEnumerable<T>s.

## Declaration (has overloads)
```c#
public static ChannelReader<T> Concat<T>(this ChannelReader<T> reader, 
                                              IEnumerable<ChannelReader<T>> other,
                                              ChannelParallelOptions options)
```
## Example
```c#
using Amphisbaena;
using Amphisbaena.Linq;

...

int[] data = new int[] { 1, 2, 3 };

var result = data
  .ToChannelReader()
  .Concat(new int[] { 4, 5},
          Array.Empty<int>(),
          new int[] { 6 }
   );
```