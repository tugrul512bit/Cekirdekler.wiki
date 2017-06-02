After v1.2.11, there is single device pipelining sub feature in pipeline namespace. It is used to build a pipeline with all stages running concurrent. This saves %50 compute time compared to a serially built version. Host-to-device transmissions, device-to-host transmissions and all kernel executions are enqueued to different command queues automatically and double buffering is allocated and handled behind the scene to make concurrency happen.

To build a pipeline, first ```DevicePipeline``` class is instantiated with a single device and a string holding all stages kernel codes as parameter:

```C#
DevicePipeline gpuPipeline = new DevicePipeline(deviceForCompute,@""+File.ReadAllText("..//..//..//test.cl") );
gpuPipeline.enableSerialMode(); // for testing serial mode which sends all commands "in order" to gpu.
```

then stages are instantiated as below:

```C#
DevicePipelineStage stage1 = new DevicePipelineStage("resize", maxImgSizeResult * maxImgSizeResult, 256);
DevicePipelineStage stage2 = new DevicePipelineStage("parameterSet", maxImgSizeResult * maxImgSizeResult, 256);
DevicePipelineStage stage3 = new DevicePipelineStage("gaussianBlur", maxImgSizeResult * maxImgSizeResult, 256);
DevicePipelineStage stage4 = new DevicePipelineStage("rotateImgRad", maxImgSizeResult * maxImgSizeResult, 256);
DevicePipelineStage stage5 = new DevicePipelineStage("blendImg", maxImgSizeResult * maxImgSizeResult, 256);
DevicePipelineStage stage6 = new DevicePipelineStage("postProcess", maxImgSizeResult * maxImgSizeResult, 256);
```

then necessary buffers are created and bound to stages:

```C#
// C# or C++ buffers
ClArray<byte> stage1Input = imageBytes; // a byte[] object taken from an image by lockbits method
ClArray<byte> stage5Input = imageBlendBytes;
ClArray<int> parameters = new int[1024];
ClArray<int> acculumulator = new int[1024];
ClArray<int> parametersPipe = new int[1024];
ClArray<int> parametersPipe2 = new int[1024];
ClArray<int> parametersPipe3 = new int[1024];
ClArray<int> parametersPipe4 = new int[1024];
ClArray<int> parametersPipe5 = new int[1024];
ClArray<int> parametersPipe6 = new int[1024];
ClArray<byte> resultImage = resultImageBytes;
ClArray<byte> pipeBuffer = new ClArray<byte>(maxImgSizeResult * maxImgSizeResult * 4);
ClArray<byte> pipeBuffer2 = new ClArray<byte>(maxImgSizeResult * maxImgSizeResult * 4);
ClArray<byte> pipeBuffer3 = new ClArray<byte>(maxImgSizeResult * maxImgSizeResult * 4);
ClArray<byte> pipeBuffer4 = new ClArray<byte>(maxImgSizeResult * maxImgSizeResult * 4);
ClArray<byte> pipeBuffer5 = new ClArray<byte>(maxImgSizeResult * maxImgSizeResult * 4);
```
most of these buffers are used as a data path between stages and some are inputs while some are outputs of pipeline. To define each buffer's role, ```DevicePipelineArray``` class is used. It can be input,output,transition(between stages) and internal(private to a stage, only used for sequential logic)

```C#
DevicePipelineArray bufInput  = new DevicePipelineArray(DevicePipelineArrayType.INPUT, stage1Input);
DevicePipelineArray bufBlendInput  = new DevicePipelineArray(DevicePipelineArrayType.INPUT, stage5Input);
var bufAccumulator = new DevicePipelineArray(DevicePipelineArrayType.INTERNAL , acculumulator);
var bufPipe1 = new DevicePipelineArray(DevicePipelineArrayType.TRANSITION , pipeBuffer);
var bufPipe2 = new DevicePipelineArray(DevicePipelineArrayType.TRANSITION , pipeBuffer2);
var bufPipe3 = new DevicePipelineArray(DevicePipelineArrayType.TRANSITION , pipeBuffer3);
var bufPipe4 = new DevicePipelineArray(DevicePipelineArrayType.TRANSITION , pipeBuffer4);
var bufPipe5 = new DevicePipelineArray(DevicePipelineArrayType.TRANSITION , pipeBuffer5);
var bufPipeParameter = new DevicePipelineArray(DevicePipelineArrayType.TRANSITION , parametersPipe);
var bufPipeParameter2 = new DevicePipelineArray(DevicePipelineArrayType.TRANSITION , parametersPipe2);
var bufPipeParameter3 = new DevicePipelineArray(DevicePipelineArrayType.TRANSITION , parametersPipe3);
var bufPipeParameter4 = new DevicePipelineArray(DevicePipelineArrayType.TRANSITION , parametersPipe4);
var bufPipeParameter5 = new DevicePipelineArray(DevicePipelineArrayType.TRANSITION , parametersPipe5);
var bufPipeParameter6 = new DevicePipelineArray(DevicePipelineArrayType.TRANSITION , parametersPipe6);
var bufResult = new DevicePipelineArray(DevicePipelineArrayType.OUTPUT , resultImage);
``` 

then these instances are bound to each stage accordingly with kernel parameter order and stages' relation:

```C#

stage1.bindArray(bufInput); // 1st parameter of kernel in kernel function definition in opencl-c string (test.cl)
stage1.bindArray(new DevicePipelineArray(DevicePipelineArrayType.INPUT, parameters)); // 2nd parameter
stage1.bindArray(bufPipeParameter); // 3rd parameter of kernel
stage1.bindArray(bufPipe1); // 4th parameter in stage1's kernel definiton

stage2.bindArray(bufPipe1); // this is same buffer that stage1's 4th parameter so it carries data to this stage
stage2.bindArray(bufPipeParameter); // this also a data path from stage1 to carry image processing related settings
stage2.bindArray(bufPipeParameter2);// this is data path beginning to next stage
stage2.bindArray(bufPipe2);         // datapath beginning for (resized and parameter-set)image data to next stage
stage2.bindArray(bufAccumulator);   // sequential logic, counts steps and adjusts settings accordingly

stage3.bindArray(bufPipe2);         // each same buffer carries data to neighbor stage if same buffer is used
stage3.bindArray(bufPipeParameter2);
stage3.bindArray(bufPipeParameter3);
stage3.bindArray(bufPipe3);         // for example, this bufPipe3 is written in this stage but is read in next stage

stage4.bindArray(bufPipe3);         // in here
stage4.bindArray(bufPipeParameter3);
stage4.bindArray(bufPipeParameter4);
stage4.bindArray(bufPipe4);

stage5.bindArray(bufPipe4);
stage5.bindArray(bufPipeParameter4);
stage5.bindArray(bufPipeParameter5);
stage5.bindArray(bufPipe5);
stage5.bindArray(bufBlendInput);   // an input in this stage, reads a second image's bytes for a blend operation

stage6.bindArray(bufPipe5);
stage6.bindArray(bufPipeParameter5);
stage6.bindArray(bufPipeParameter6);
stage6.bindArray(bufResult);         // output image is resized + rotated + blurred + blended version of input image

```

then prepared stages are added to pipeline with increasing order of their position in the pipeline:

```C#
gpuPipeline.addStage(stage1); 
gpuPipeline.addStage(stage2);
gpuPipeline.addStage(stage3);
gpuPipeline.addStage(stage4);
gpuPipeline.addStage(stage5);
gpuPipeline.addStage(stage6);
```

at last the only thing left is to start feeding the pipeline:

```C#
parameters[0] = wImg;
parameters[1] = hImg;
parameters[2] = maxImgSizeResult;
parameters[3] = i + 1;
parameters[4] = 225;
parameters[5] = 50; 
parameters[6] = 50;
parameters[7] = imgBlend.Width;
parameters[8] = imgBlend.Height;

                    
// pipeline starts working here
gpuPipeline.feedAsyncBegin();
// Oland(Advanced Micro Devices, Inc.) is a 5 compute unit processor that completes all stages in 17 ms
// serial mode is 39 ms which is more than %50 slower because serial code is less efficient
// kernels, device to host transmissions, host to device transmissions and this C# code area runs concurrently
// here runs asynchronously to gpgpu codes

// and ends here
gpuPipeline.feedAsyncEnd();
```

there are also other ways of feeding:

```C#
gpuPipeline.feedAsync((Action)delegate { /* async host codes here */ }); // blocks until finished while running some host code

or

gpuPipeline.feed(); /* simply blocks until finished */
```

***

```gpuPipeline.enableSerialMode();``` makes stages run one by one and give results in single feed while ```enableParallelMode()``` makes it parallel again so result-feed latency increases to M feed steps with each step having much less time latency than serial mode so throughput increases.