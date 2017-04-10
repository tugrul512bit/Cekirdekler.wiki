This is more appropriate for single-device scenarios. Developer can add more kernels by their names separated by space, comma, semicolon,minus and new-line-character. All  name-listed kernels are executed one after another in same command queue and whole operation is taken as single operation for profiling and load balancing.

```C#
f.compute(gpu, 1, "sortParticles findNeighbors,calculateForces;movePArtices", 1024); 
```

For multiple-device multipe-kernel execution, there has to be multiple compute method calls since arrays are synchronized on only RAM(C# arrays or C++ arrays), not on devices. Results of all devices are joined in RAM, then it is read by all devices on the next compute call.
