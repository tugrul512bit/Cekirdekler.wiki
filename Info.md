`ClArray<T>`

* faster than `T[]` in everything, except host-side array access. C# has extra overhead for virtual method overriding and indexer implementation.

* If array initialization takes too much time, use opencl for it too.

***

`stream`

* faster in low compute-to-data ratio(streaming) kernels, slower in global-memory heavy(more re-use, random access) kernels.
* even faster with `ClArray<T>`, or even slower with memory heavy kernels.

***

`pipelining`

* faster when `.compute` has a lot of latency to hide, slower when its already at limits
* faster with more CPU threads

***

`local work size`

* increasing makes load balancing(and pipelining) harder, but may increase device-side efficiency(ALU occupation)
* all devices have same local size

***

`global workitem id`

* only first device's first workitem gets it zero, unless the optional offset parameter is set in `compute()`
* multiple devices and multiple pipeline blobs all have proper global and local indexings but not workgroup ids.

***

`workgroup id`

* starts from zero for each device
* pipelining means P times kernel executions, which means each blob starts from zero `workgroup id`

***

`load balancing`

* iterative adaptation strength is hardcoded, can be changed easily, or even be improved to take into consideration of latest N-iterations to elliminate OS interrupt based spikes corrupting balance.
* more devices make it more resistant to OS hiccups since interruption of all devices at the same iteration is less possible than only 1 interruption.
* doesn't do anything for a single device

***
