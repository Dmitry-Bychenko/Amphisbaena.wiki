# All
Test if all `ChannelReader` items meet given `condition`. Note, that empty channel always meets arbitrary condition.

## Declaration (has overloads)
```c#
public static async Task<bool> All<T>(this ChannelReader<T> reader,
                                           Func<T, bool> condition,
                                           ChannelParallelOptions options)
```
## Example
```c#
using Amphisbaena;
using Amphisbaena.Linq;

...

int[] data = new int[] {1, 2, 3};

bool evenNumbersOnly = await data
  .ToChannelReader()
  .All(item => item % 2 == 0);
```