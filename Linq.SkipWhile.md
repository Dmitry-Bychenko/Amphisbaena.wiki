# SkipWhile
Skips items in `ChannelReader` while condition meets. 

## Declaration (has overloads)
```c#
public static ChannelReader<T> SkipWhile<T>(this ChannelReader<T> reader,
                                                 Func<T, bool> condition,
                                                 ChannelParallelOptions options)
```
## Example
```c#
using Amphisbaena;
using Amphisbaena.Linq;

...

int[] data = new int[] {1, 2, 3, 4, 5, 6, 7, 8, 9};

int sum = await data
  .ToChannelReader()
  .SkipWhile(item => item <= 4) 
  .Aggregate((s, a) => s + a);
```