**C3060** with 2 cores @1.6GHz and 1 iGPU(HD-400) with 12 cores @600MHz:

## Device Performance

Generally adding just 1 CPU-core to a GPU doesn't add more performance, but decrease it if data doesn't fit cache and both devices share same memory.  

<table>
<tr><td></td><td>CPU-C#</td><td>CPU-1core-OpenCL</td><td>iGPU OpenCL</td><td>CPU+iGPU OpenCL</td></tr>
<tr><td>c=sqrt(a)+pow(b,0.5) for 1M elements, 100 repeats</td><td>18118ms</td><td>22409ms</td><td>3211ms</td><td>4450ms</td>
<tr><td>c=exp(sin(a)+cos(b))</td><td>3523ms</td><td>1196ms</td><td>174ms</td><td>292ms</td></tr>
</table>