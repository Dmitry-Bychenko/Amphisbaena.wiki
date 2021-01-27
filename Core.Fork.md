# Fork



## Declaration (has overloads)
```c#
ublic static ChannelReader<T>[] Fork<T>(this ChannelReader<T> reader,
                                             IEnumerable<Func<T, bool>> conditions,
                                             ChannelParallelOptions options)
```
## Example
```c#
using Amphisbaena;
using Amphisbaena.Linq;

...

```