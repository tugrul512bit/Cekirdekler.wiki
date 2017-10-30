Just a random page containing random information to be used later. Don't read this page if you don't need random things.

```C++

uint wang_hash(uint seed)
                {
                    seed = (seed ^ 61) ^ (seed >> 16);
                    seed *= 9;
                    seed = seed ^ (seed >> 4);
                    seed *= 0x27d4eb2d;
                    seed = seed ^ (seed >> 15);
                    return seed;
                }
            
                void wang_rnd_0(__global unsigned int * rastgeleint,int id)                
                {
                    uint maxint=0;
                    maxint--;
                    uint rndint=wang_hash(id);
                    rastgeleint[id]=rndint;
                }

                float wang_rnd(__global unsigned int * rastgeleint,int id)                
                {
                    uint maxint=0;
                    maxint--;
                    uint rndint=wang_hash(rastgeleint[id]);
                    rastgeleint[id]=rndint;
                    return ((float)rndint)/(float)maxint;
                }

                __kernel void rnd_0(__global unsigned int * rastgeleint)
                {
                    int id=get_global_id(0);
                    wang_rnd_0(rastgeleint,id);
                    
                }

                __kernel void rnd_1(__global unsigned int * rastgeleint, __global float *basinc, __global int *rgba)
                {
                    int id=get_global_id(0);
                    basinc[id]=wang_rnd(rastgeleint,id);
                    rgba[id] = ((int)(basinc[id] * 255) << 24) | ((int)(basinc[id] * 255) << 16) | ((int)(basinc[id] * 255) << 8) | ((int)(basinc[id] * 255));
                }
```
