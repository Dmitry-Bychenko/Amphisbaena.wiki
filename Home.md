# Amphisbaena 
![Amphisbaena](https://github.com/Dmitry-Bychenko/Amphisbaena/blob/master/Images/Amphisbaena.png)

[Amphisbaena](https://en.wikipedia.org/wiki/Amphisbaena) is a mythological serpent with a head at each end.

This .Net 5 library is LINQ to [ChannelReader](https://docs.microsoft.com/en-us/dotnet/api/system.threading.channels.channelreader-1?view=net-5.0). Unlike standard **LINQ to objects** which is in fact LINQ to [IEnumerable<T>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-5.0) this implementation is *eager* (not *lazy*) and *asynchronous*.

 