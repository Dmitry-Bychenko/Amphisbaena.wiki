# FirstOrDefault
First (or default on empty reader) item in `ChannelReader`. 

## Declaration (has overloads)
```c#
public static async Task<T> FirstOrDefault<T>(this ChannelReader<T> reader,
                                                   Func<T, bool> condition,
                                                   T defaultValue,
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
  .FirstOrDefault();
```