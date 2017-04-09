Cekirdekler API simply outputs selected info string to console. In future versions, it will be diverted to log files with indices.

**Get selected platforms' info:**

code:

```C#
Cekirdekler.Hardware.ClPlatforms platforms = Cekirdekler.Hardware.ClPlatforms.all();
platforms.logInfo();
```

output:
 
```C#
Selected platforms:
#0:
Platform name: Intel(R) OpenCL
Vendor name..: Intel(R) Corporation
Devices......: CPUs=1      GPUs=1        Accelerators=0
```

**Get selected devices' info:**

code:

```C#
Cekirdekler.Hardware.ClPlatforms platforms = Cekirdekler.Hardware.ClPlatforms.all();
var selectedDevices = platforms.platformsIntel().devicesWithHostMemorySharing();
selectedDevices.logInfo();
```

output:

```C#
Selected devices:
#0: Intel(R) Celeron(R) CPU  N3060  @ 1.60GHz(Intel(R) Corporation)     number of compute units:   2    type:CPU      memory: 3.83GB
#1: Intel(R) HD Graphics 400(Intel(R) Corporation)                      number of compute units:  12    type:GPU      memory: 1.52GB
```

Getting load balancer performance:

relevant code:

```C#
numberCruncher.performanceFeed = true;
// then calls array.compute(numberCruncher,.....) n times
```

output:

```C#
Compute-ID: 1  ----- Load Distributions:  [50.0%] - [50.0%] -----------------------------------------------------
Device 0(stream): Intel(R) Celeron(R) CPU  N3060   ||| time: 60.96ms, workitems: 8,192
Device 1(stream): Intel(R) HD Graphics 400         ||| time: 30.93ms, workitems: 8,192
-----------------------------------------------------------------------------------------------------------------



Compute-ID: 1  ----- Load Distributions:  [45.3%] - [54.7%] -----------------------------------------------------
Device 0(stream): Intel(R) Celeron(R) CPU  N3060   ||| time: 1.37ms, workitems: 7,424
Device 1(stream): Intel(R) HD Graphics 400         ||| time: .94ms, workitems: 8,960
-----------------------------------------------------------------------------------------------------------------



Compute-ID: 1  ----- Load Distributions:  [42.2%] - [57.8%] -----------------------------------------------------
Device 0(stream): Intel(R) Celeron(R) CPU  N3060   ||| time: .6ms, workitems: 6,912
Device 1(stream): Intel(R) HD Graphics 400         ||| time: 1.02ms, workitems: 9,472
-----------------------------------------------------------------------------------------------------------------



Compute-ID: 1  ----- Load Distributions:  [46.9%] - [53.1%] -----------------------------------------------------
Device 0(stream): Intel(R) Celeron(R) CPU  N3060   ||| time: .55ms, workitems: 7,680
Device 1(stream): Intel(R) HD Graphics 400         ||| time: .99ms, workitems: 8,704
-----------------------------------------------------------------------------------------------------------------



Compute-ID: 1  ----- Load Distributions:  [51.6%] - [48.4%] -----------------------------------------------------
Device 0(stream): Intel(R) Celeron(R) CPU  N3060   ||| time: .85ms, workitems: 8,448
Device 1(stream): Intel(R) HD Graphics 400         ||| time: 1.29ms, workitems: 7,936
-----------------------------------------------------------------------------------------------------------------
```