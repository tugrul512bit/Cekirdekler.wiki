As with programming tradition, here is a hello world program that is doing nothing but writing "hello world" for 1000 times to console: 


```C#
            Cekirdekler.ClNumberCruncher cr = new Cekirdekler.ClNumberCruncher(
                Cekirdekler.AcceleratorType.GPU, @"
                    __kernel void hello(__global char * arr)
                    {
                        printf(""hello world"");
                    }
                ");

            Cekirdekler.ClArray<byte> array = new Cekirdekler.ClArray<byte>(1000);
            array.compute(cr, 1, "hello", 1000, 100); 
```

this code creates a context for each device, handles necessary buffer copies automatically but ofcourse doesn't use in kernel as seen, creates 10 workgroups each with 100-workitems making 1000 workitems totally and distributes them to all GPUs found in system and then just prints "hello worldhello worldhello worldhello worldhello worldhello world...". The parameter "1" here is its compute id for the load balancer and performance counter to differentiate this hello world computation from other computations.

Be careful though, byte in C# is unsigned, char in opencl-c(C99 constrained) is signed so you may need a `uchar` in your real kernel. Some beta drivers of GPUs are also problematic with `printf` so be careful about having a fully-opencl-compatible system setup. You can test and benchmark your system with <a href="https://compubench.com/result.jsp?benchmark=compu15d">compubench</a>.

