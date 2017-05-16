

## Device Performance

Generally adding just 1 CPU-core to a GPU doesn't add more performance, but decrease it if data doesn't fit cache and both devices share same memory.  I wish I had a VEGA or VOLTA GPU to compare but these are all I've got.

**Celeron N3060 with 2 cores @1.6GHz and 1 iGPU(HD-400) with 12 cores @600MHz (laptop on battery):**

<table>
<tr><td></td><td>CPU-C#</td><td>CPU-1core-OpenCL</td><td>iGPU OpenCL</td><td>CPU+iGPU OpenCL</td></tr>
<tr><td>c=sqrt(a)+pow(b,0.5) for 1M elements, 100 repeats</td><td>18118ms</td><td>22409ms</td><td>3211ms</td><td>4450ms</td>
<tr><td>c=exp(sin(a)+cos(b))</td><td>3523ms</td><td>1196ms</td><td>174ms</td><td>292ms</td></tr>
</table>

**FX8150 with R7-240(320 cores):**


<table>
<tr><td></td><td>CPU-C#</td><td>CPU-7core-OpenCL</td><td>GPU OpenCL</td><td>CPU+GPU OpenCL</td></tr>
<tr><td>c=a+b for 4M elements</td><td>39.9ms</td><td>4.7ms</td><td>12.4ms</td><td>4.5ms</td>
<tr><td>image resize from 2592x1944 to 512x512</td><td>23.5ms(System.DrawImage)</td><td>6.4ms</td><td>6.3ms</td><td>5.7ms</td>
</table>

 - pipelining increases performance when compute latency is comparable to buffer access/copy latency and only if there are enough cpu threads to control all work-scheduling fast enough. Otherwise, it decreases performance as in this "low-end laptop on battery" example.

