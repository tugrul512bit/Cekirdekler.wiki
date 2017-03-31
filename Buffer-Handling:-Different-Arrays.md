Cekirdekler API lets one use different type of arrays from different contexts:

* C# arrays as `float[]`, `int[]`, `uint[]`, `char[]`, `byte[]`, `double[]`, `long[]`
* C++ array wrappers as `ClFloatArray`,`ClIntArray`,`ClUIntArray`,`ClCharArray`,`ClByteArray`,`ClDoubleArray`,`ClLongArray` that are faster for streaming data.
* ClArray&lt;T&gt; that can work as C# arrays or C++ array wrapper when needed  