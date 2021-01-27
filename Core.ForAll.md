# ForAll


## Declaration (has overloads)
```c#
public static async Task ForAll<T>(this ChannelReader<T> reader,
                                        Action<T> action,
                                        ChannelParallelOptions options)
```
## Example
```c#
using Amphisbaena;
using Amphisbaena.Linq;

...

```