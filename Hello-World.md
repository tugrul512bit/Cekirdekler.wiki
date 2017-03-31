As with programming tradition, here is a hello world program that is doing nothing but writing "hello world" for 1000 times to console: 

`

            Cekirdekler.ClNumberCruncher cr = new Cekirdekler.ClNumberCruncher(
                Cekirdekler.AcceleratorType.GPU, @"
                    __kernel void hello(__global char * arr)
                    {
                        printf(""hello world"");
                    }
                ");

            Cekirdekler.ClArray<byte> array = new Cekirdekler.ClArray<byte>(1000);
            array.compute(cr, 1, "hello", 1000, 100); 
`

this code creates a context for each device, handles necessary buffer copies automatically but ofcourse doesn't use in kernel as seen, just prints "hello worldhello worldhello worldhello worldhello worldhello world...".