There are a whole lot of features in Cekirdekler API so one may not need %90 of them in first place. To pick the best feature to begin with (for GPGPU beginners), here is a list of reasons tied to a list of features:

* > I have a kernel to try just for learning OpenCL and comparing its perfromance against naive single thread solutions

    1. Just start with a "hello world" and adjust it until it suits your compute requirements.
    2. Be sure to have an opencl supporting device such as ```GPU``` or ```CPU``` and pick carefully that with ```AcceleratorType.GPU``` as device parameter.
    3. If you don't know anything about OpenCL, just start with only ```AcceleratorType.CPU``` first. 
    4. If you have more than one device, pick only one, using explicit device selection then apply it as parameter to hello world ClNumberCruncher constructor.

* > I have a kernel that is embarrassingly paralel on both data and workitems in its nature

    1. "Hello world" again. But this time you can enable features like ```event driven pipelining``` or ```driver controlled pipelining``` with a single true/false parameter in same compute() method, to make it faster if it benefits from overlapped data movement+compute. 
    2. This time also multiple GPUs are better since there is load balancer working automatically. All devices share accordingly with their performances. Most performant device gets most percentage of work.

* > I need to build a custom pipeline with stages overlapped so I can squeeze latest bits of performance out of my GPU

    1. There is ```SingleGPUPipeline``` namespace in ```Pipeline``` namespace which is in ```Cekirdekler``` namespace.
    2. Create buffers for all stages, create all stages, create pipeline by this namespace.
    3. Works with only a single device.

* > Not even a single one of my kernels is not separable to multiple devices(load balancing) nor smaller blobs(driver/event pipelining). But I need all my GPUs work at the same time.
 
    1. Either use single gpu pipeline again, or use simple hello world without any pipelining feature. Then prepare a custom network to use all GPUs this way, with explicit control of your genuine scheduling logic. Or, read (2)
    2. If you have multiple devices, use ```Pipeline``` namespace for a ```device to device pipeline``` feature to have data flow from host to a gpu then to another gpu and back to host finally. This at least lets one use all GPUs when there are multiple kernels that send data to next kernel and not separable in terms of workitems.

* > I don't want the API to synchronize data between host and device at every single kernel for me. I want all kernel compute() instances handled at once. I have only a single device and I don't need driver/event pipelining.

    1. Enable ```enqueue mode``` from the ClNumberCruncher instance
    3. (optional) Enable ```no compute mode``` from ClNumberCruncher instance ---> this is async
    4. (optional) Do all compute() (for only data upload and data download)---> this is async
    5. (optional) Disable ```no compute mode```  from ClNumberCruncher instance---> this is async
    6. Do any number of compute() (for data upload, compute, data download)---> this is async
    3. (optional) Enable ```no compute mode``` from ClNumberCruncher instance---> this is async
    4. (optional) Do all compute() (for only data upload and data download)---> this is async
    5. (optional) Disable ```no compute mode```  from ClNumberCruncher instance---> this is async
    6. Do some host side C# work while GPU is bust computing all those ---> inherently async to GPU
    7. Disable ```enqueue mode``` from  ClNumberCruncher instance (this blocks until all finished)

* > I need to upload data to GPU, repeat a kernel N times(with same global/local size), then download results to C#. 

    1. Set "Repeat count" property of ClNumberCruncher to a desired value.
    2. compute()  // blocks
    3. Reset repeat count if not needed to repeat anymore.
    4. also usable with enqueue mode
    5. also usable on a series of different kernels: "kernel1 kernel2 kernel3" gets repeated with same order N times
    6. if you need a counting/resetting kernel added to end of each iteration of repeats, set "repeat kernel name" field to a kernel name. Then repeating 3 consecutive kernels becomes "kernel1 kernel2 kernel3 repeatKernel kernel1 kernel2 kernel3 repeatKernel kernel1 kernel2 ...."
    7. copying same kernel name in string parameter(separated with spaces, commas, ..) is also equivalent to repeating it but somewhat less efficient for some machines with less string performance.
    

* > I have C# arrays with primitive elements such as floats and bytes but I need to use them directly.

    1. To start compute(), first array parameter has to be a ```ClArray<Type>``` and it can be initialized as:
    ``` 
    byte [] myArray = new byte[1024];
    ClArray<byte> myWrapper = myArray; // binds itself to C# array, pins it for compute
    ```
    2. Then you can add additional parameters of pure C# type as you wish before compute():
    ```
    byte[] myArray = new byte[1024];
    ClArray<byte> myWrapper = myArray;
    float[] myArray2 = new float[1024];
    myWrapper.nextParam(myArray2).compute();
    ```
    here myArray2 could be of ```float[], byte[], ...,  ClArray<float>``` and multiple of them can be added at once.
    3. Using C# arrays directly has some performance pitfalls such as making extra buffer copies between host and host before going to device. Creating a ClArray instance with "new" uses C++ arrays internally and not only does less copies when possible, but also is aligned to 4096-byte boundaries for even faster access. 
    4. ```Single device pipeline``` feature can get pure C# arrays as buffers without using any ClArray, for each stage.



