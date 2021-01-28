# Merge

Merges several readers into one.

## Declaration (has overloads)
```c#
public static ChannelReader<T> Merge<T>(this IEnumerable<ChannelReader<T>> readers,
                                             ChannelParallelOptions options)
```
## Example
```c#
using Amphisbaena;
using Amphisbaena.Linq;

...

```