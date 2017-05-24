(v1.2.7+) If thousands of lightly loaded kernels are needed to be run consecutively without host-device synchronization, enqueue mode can be activated before computations begin and be deactivated after the end. Below example enqueues 3 different array operations with different number of workitems for 10k times and synchronizes with host only on the last line where enqueue mode is disabled. Performance difference versus normal execution is more than 30 times and there is felexibility to use different global range values per compute when compared to "kernel repeat" version where all kernels execute at same global range value.

```C#
ClNumberCruncher cr = new ClNumberCruncher((ClPlatforms.all().gpus()[0]),kernelString);
cr.enqueueMode = true;

// considering all data is already in GPU so no need to re-get any data
data0.read=false; data1.read=false; data2.read=false; 
data0.write=false; data1.write=false; data2.write=false; 

for (int i = 0; i < 10000; i++)
{
    data0.compute(cr, 1, "vecAdd", 1024); // adds to commandQueue
    data1.compute(cr, 1, "vecAdd", 512);  // adds to commandQueue
    data2.compute(cr, 1, "vecAdd", 256);  // adds to commandQueue
}

cr.enqueueMode = false; // equivalent to clFinish(commandQueue)
cr.lastComputePerformanceReport(); // performance report to console
// without enqueueMode: 1200 miliseconds, with enqueueMode: 35 miliseconds
```

This works only for single GPU number crunchers and device to device pipeline stages. For device to device pipelines, each stage has its own enqueueMode field to enable faster multi-kernel execution per stage(disabled by default) so this must be used with single-device pipeline stages only. Performance gain is similar to number cruncher version and input data is read only once, instead of many times(one for each kernel). Then output is written only once, getting more performance with a simple change in behavior.