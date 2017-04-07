Although the v1.0.x versions use automatic selection of all XYZ types like

```C#
     ClNumberCruncher cruncher = new ClNumberCruncher(AcceleratorType.GPU|AcceleratorType.CPU, kernelString);
```

now with v1.1.x+, it can be chosen using `Hardware` namespace like in these examples:

```C#
     Hardware.ClPlatforms platforms = Hardware.ClPlatforms.all();
     ClNumberCruncher cruncher = new ClNumberCruncher(platforms.cpus(), kernelString);
     // or with these:
     platforms.devicesIntel()
     platforms.devicesWithDedicatedMemory()
     platforms.devicesWithDedicatedMemory()
     platforms.platformsAmd().gpus()
     platforms.platformsAmd().gpus().devicesWithMostComputeUnits()[0] // selects fury-x over fury

```