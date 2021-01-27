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

```