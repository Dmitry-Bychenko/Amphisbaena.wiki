# Cast
Cast all ChannelReader items into given type. Throws `InvalidCastException` exception if cast can't be done.

## Declaration (has overloads)
```c#
public static ChannelReader<T> Cast<T, S>(this ChannelReader<S> reader, 
                                               ChannelParallelOptions options)
```
## Example
```c#
using Amphisbaena;
using Amphisbaena.Linq;

...

int[] data = new int[] {1, 2, 3};

var longs = await data
  .ToChannelReader()
  .Cast<int, long>();
```