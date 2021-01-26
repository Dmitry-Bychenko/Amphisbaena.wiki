# First
First item in `ChannelReader`. `InvalidOperationException` exception is thrown on empty reader. 

## Declaration (has overloads)
```c#
public static async Task<T> First<T>(this ChannelReader<T> reader,
                                          Func<T, bool> condition,
                                          ChannelParallelOptions options)
```
## Example
```c#
using Amphisbaena;
using Amphisbaena.Linq;

...

int[] data = new int[] {1, 2, 3, 4, 5, 6, 7, 8, 9};

int first = await data
  .ToChannelReader()
  .First();
```