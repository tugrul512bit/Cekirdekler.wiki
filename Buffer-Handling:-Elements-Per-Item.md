In real world applications, a workitem accesses more than just a single array element. Processing pixels is a clear example to that. In case of turning an image into a grayscale version, every workitem needs to process at least 1 pixel and each pixel has different channels generally. 

Here in this example, a RGBA structure for each pixel is assumed to be given in a buffer:

```C#
            ClNumberCruncher cr = new ClNumberCruncher(
                AcceleratorType.GPU, @"
                    __kernel void grayscale(__global uchar * rgba)
                    {
                        int i=get_global_id(0);
                        uchar r=rgba[i*4];
                        uchar g=rgba[i*4+1];
                        uchar b=rgba[i*4+2];
                        uchar a=rgba[i*4+3];
                        int total=(r+g+b+255)>>2;
                        r=g=b=total;
                        rgba[i*4]=r;
                        rgba[i*4+1]=g;
                        rgba[i*4+2]=b;
                        rgba[i*4+3]=a+2;
                    }
                ");

            ClArray<byte> rgba = new ClArray<byte>(1000);
            rgba.numberOfElementsPerWorkItem = 4;
            rgba.compute(cr, 1, "grayscale", 250, 25);
```

important part are the `numberOfElementsPerWorkItem` flag and the ratio of buffer-size(1000) to global range(250). API takes 25 local sized chunks for work and 25*4=100 sized chunks for buffer copies from host to device and opposite direction. Developer is responsible to keep these values in logical limits to evade any buffer overflows and workitem access violations.