This is a measure of smallest un-breakable thread group size for calculations in Cekirdekler API and OpenCL. This changes with different usage cases as below:

* Single GPU, no pipelining: grain size = (local)`workgroup size`. User must choose local size exact divisor of global size.
* Single GPU, N-blob pipelining: grain size= `local size * N`. Global size must be exact multiple of this value.
* M-GPU, no pipelining: grain size = (local)`workgroup size`. To balance between devices, this size of workitems are moved. Global size must be exact multiple of this value. Minimum global size must also be `local size * M`
* M-GPU, N-blobs for pipelining: Pipelining blobs are per device. Grain size = `workgroup size * N` to be swapped between devices for load balancing. Minimum global size must also be    `local size * N * M`.

Global size equal to the minimum value can only equally distribute workitems among devices since any move means making one device completely useless.

Example:

     3 GPUs, 1024 workitems total, 256 local size: 
     load balancing: bad (one device must always be 512 workitems and others 256)
     pipelining: 0


     3 GPUs, 1024 workitems total, 64 local size:
     load balancing: good (a device can have any value between 64 and 886) 
     pipelining: can have 4 blobs per device with poor load balancing since grain size is now 256 and exact divisor of 1024

     3 GPUs, 16384 workitems total, 128 local size
     load balancing: fine grained
     pipelining: can have 8 blobs per device and good load balancing or 