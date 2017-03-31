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
* Multiplies needed CPU threads with number of devices. All devices enable/disable pipelining.

***

`local work size`

* increasing makes load balancing(and pipelining) harder, but may increase device-side efficiency(ALU occupation)
* all devices have same local size
* all devices get proper local workitem id

***

`global workitem id`

* Only first device's first workitem gets it zero, unless the optional offset parameter is set in `compute()`. So global id is continuous through all global range distributed to devices. One device's last item id is one less than next device's first item id.
* Multiple devices and multiple pipeline blobs all have proper global and local indexings but not workgroup ids.

***

`workgroup id`

* Starts from zero for each device
* Pipelining means P times kernel executions, which means each blob starts from zero `workgroup id`


***

`load balancing`

* Iterative adaptation strength is hardcoded, can be changed easily, or even be improved to take into consideration of latest N-iterations to elliminate OS interrupt based spikes corrupting balance.
* More devices make it more resistant to OS hiccups since interruption of all devices at the same iteration is less possible than only 1 interruption.
* Doesn't do anything for a single device

***
