Behavior of different parameter values for different devices:

### Performance for C[i]=B[i]+A[i] with multiple gpus

<table>
<tr><td></td><td colspan="4">Partial Read = false</td><td colspan="4">Partial Read = true</td></tr>
<tr><td></td><td colspan="2">Streaming=false</td><td colspan="2">Streaming=true</td><td colspan="2">Streaming=false</td><td colspan="2">Streaming=true</td></tr>
<tr><td></td><td>float[]</td><td>ClFloatArray</td><td>float[]</td><td>ClFloatArray</td><td>float[]</td><td>ClFloatArray</td><td>float[]</td><td>ClFloatArray</td></tr>
<tr><td>CPU</td><td>

```diff
+     

```
</td><td>

```diff
++    

```

</td><td>

```diff
+     

```

</td><td>

```diff
++    

```

</td><td>

```diff
+++   

```

</td><td>

```diff
++++  

```

</td><td>

```diff
+++   

```

</td><td>

```diff
++++  

```

</td></tr>
<tr><td>iGPU</td><td>

```diff
+     

```
</td><td>

```diff
++    

```

</td><td>

```diff
+     

```

</td><td>

```diff
++    

```

</td><td>

```diff
++   

```

</td><td>

```diff
+++  

```

</td><td>

```diff
++   

```

</td><td>

```diff
+++  

```

</td></tr>
<tr><td>dGPU</td><td>

```diff
---     

```
</td><td>

```diff
-    

```

</td><td>

```diff
-     

```

</td><td>

```diff
+    

```

</td><td>

```diff
+   

```

</td><td>

```diff
++  

```

</td><td>

```diff
++   

```

</td><td>

```diff
+++  

```

</td></tr>

</table>

**Pipelining speedup on dGPU for float[]:**
```diff
+++  non-streaming
++  streaming

``` 
**Pipelining speedup on iGPU for float[]:**
```diff
+ non-streaming  
++ streaming
```
**Pipelining speedup on CPU for float[]:**
```diff
- non-streaming  
-- streaming
```