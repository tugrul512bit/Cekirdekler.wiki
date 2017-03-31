Cekirdekler API lets one use different type of arrays from different contexts:

* C# arrays as `float[]`, `int[]`, `uint[]`, `char[]`, `byte[]`, `double[]`, `long[]`
* C++ array wrappers `ClFloatArray`,`ClIntArray`,`ClUIntArray`,`ClCharArray`,`ClByteArray`,`ClDoubleArray`,`ClLongArray` that are faster for streaming data.
* `ClArray<T>` that can switch between C# arrays or C++ array wrappers(`ClFastArr<T> for CLFloatArray ...`) whenever needed.  