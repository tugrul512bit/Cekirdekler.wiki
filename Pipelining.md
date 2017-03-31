Pipelining is used when a system can work on different things concurrently and it hides latencies of some stages. In case of a GPU, there could be a buffer read, a buffer write and a kernel execution happening at the same time. For more advanced(new) GPUs, even multiple instances of same type operations can be executed. All these are harnessed by using multiple commandqueues for each opencl device. Even a cheap  R7-240 AMD GPU can work with 16 queues concurrently in same context. This makes it easier to top its performance and get closer to its advertised performance limits.

Cekirdekler API supports two types of pipelining. One favors event-based control to overlap reads, writes and computes while the other favors driver-based control to overlap whole read+compute+write operations as blobs(seems to be more efficient since no event overhead exists).

To enable pipelining, some optional parameters(for `.compute()`) are needed to be adjusted and `partialRead` flag must be set. If a workitem in a kernel accesses randomy to any element of array, it is not applicable for partial reading since there is no synchronization between workgroups in a kernel and pipelining already needs a divisible work such as adding 3 to all elements(**embarrassingly parallel**). But, if a workitem accesses to only its own workgroups' array range, it is applicable for pipelining no matter what array access pattern it is using.

Arrays with `partialRead=false` are not taken into pipeline but is read at once before pipelining begins, so developer can still have global array access for some arrays for some pipelined kernels with pipelined arrays.

Here is how pipelining is activated:
```C#
     ClArray<float> a = new ClArray<float>(1024*1024);
     a.partialRead = true;
     a.compute(cr, 1, "loadBalanceTest", 1024*1024, 64,0,true,Cores.PIPELINE_EVENT,4);
                                                          ^     ^                  ^
                                                          |     |                  |
                                                          |   type of pipeline     |
                                                 enables pipelining                |
                                                                         number of blobs
                                                                             in each 
                                                                            queue  type

```                 

the pipelining option divides each devices own global range into P(4 in this example) parts and those parts are synchronized at each sync point with events like in this scheme:
```C++
     q1: read blob 1   sync   read blob 2   sync   read blob 3    sync   read blob 4   sync   idle         sync
     q2:    idle       sync   compute 1     sync   compute 2      sync   compute 3     sync   compute 4    sync
     q3:    idle       sync     idle        sync   write blob 1   sync   write blob 2  sync   write blob 3 sync write last blob
```