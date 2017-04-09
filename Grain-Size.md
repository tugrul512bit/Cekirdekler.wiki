This is a measure of smallest un-breakable thread group size for calculations in Cekirdekler API. This changes with different usage cases as below:

* Single GPU, no pipelining: grain size = (local)`workgroup size`. User must choose local size exact divisor of global size.
* Single GPU, N-blob pipelining: grain size= `local size * N`. Global size must be exact multiple of this value.
* M-GPU, no pipelining: grain size = (local)`workgroup size`. To balance between devices, this size of workitems are moved. Global size must be exact multiple of this value. Minimum global size must also be `local size * M`
* M-GPU, N-blobs for pipelining: Pipelining blobs are per device. Grain size = `workgroup size * N` to be swapped between devices for load balancing. Minimum global size must also be    `local size * N * M`.

Global size equal to the minimum value can only equally distribute workitems among devices since any move means making one device completely useless.