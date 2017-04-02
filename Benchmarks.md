**C3060** with 2 cores @1.6GHz and 1 iGPU(HD-400) with 12 cores @600MHz:

## Device Performance

<table>
<tr><td></td><td>CPU-C#</td><td>CPU-1core-OpenCL</td><td>iGPU OpenCL</td><td>CPU+iGPU OpenCL</td></tr>
<tr><td>vector add: c=a+b 256k elements, 100 iterations</td><td>127ms</td><td></td><td></td><td></td>
<tr><td>vector add: c=a+b 16M elements, 100 iterations</td><td>8034ms</td><td>21987ms</td><td>16348</td><td>17812ms</td></tr>
</table>