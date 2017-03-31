Load balancer uses a type of **successive over-relaxation** method that works over iterations for convergence to stability. To see it in action, `performanceFeed` property of number cruncher is set and results are fed to console:
```C#
            ClNumberCruncher cr = new ClNumberCruncher(
                AcceleratorType.GPU|AcceleratorType.CPU, // 2 devices to distribute load 
                @"
                    __kernel void loadBalanceTest(__global float * a)
                    {
                        int i=get_global_id(0);
                        a[i]+=sin(i);  // sine function: somewhat hard to compute                 
                    }
            ");
            cr.performanceFeed = true; // report to console

            ClArray<float> a = new ClArray<float>(1024*1024); // 1M elements = 4M data, too much to copy
            a.partialRead = true;      // efficient array partitioning
            for(int i=0;i<1000;i++)
                a.compute(cr, 1, "loadBalanceTest", 1024*1024, 64); 
                // 1M workitems total, 64 workitems per workgroup
```