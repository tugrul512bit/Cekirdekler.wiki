This is more appropriate for single-device scenarios. Developer can add more kernels by their names separated by space, comma, semicolon,minus and new-line-character. All  name-listed kernels are executed one after another in same command queue and whole operation is taken as single operation for profiling and load balancing.

```C#
f.compute(gpu, 1, "sortParticles findNeighbors,calculateForces;movePArtices", 1024); 
```

For multiple-device multipe-kernel execution, there has to be multiple compute method calls since arrays are synchronized on only RAM(C# arrays or C++ arrays), not on devices. Results of all devices are joined in RAM, then it is read by all devices on the next compute call.

***

v1.2.6 adds a "kernel repeat" feature to decrease total latency when developer needs kernel(s) repated with less latency. This feature converts the workflow of

```
READ-DATA ---> COMPUTE ---> WRITE-RESULTS
```

to

```
READ-DATA ---> COMPUTE COMPUTE COMPUTE .... (N times total) COMPUTE ---> WRITE-RESULTS
```

so once a data is uploaded, it can be repeatedly computed before results are taken back to host side.

To repeat kernels, repeat count value needs to be specified before the compute method is called:

```C#
numberCruncher.repeatCount=N;
```
this value is 1 by default and can't be zero or negative(even if set, corrects to 1)

