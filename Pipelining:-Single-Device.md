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


