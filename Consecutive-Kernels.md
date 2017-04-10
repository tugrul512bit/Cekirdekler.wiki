This is more appropriate for single-device scenarios. Developer can add more kernels by their names separated by comma, semicolon,minus and new-line-character. All  name-listed kernels are executed one after another in same command queue and whole operation is taken as single operation for profiling and load balancing.

```C#
  f.compute(gpu, 1, "sortParticles findNeighbors calculateForces movePArtices", 1024); 
```