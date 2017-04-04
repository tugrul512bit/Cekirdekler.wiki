Structure of namespaces and classes:

* Cekirdekler
* * ClArrays: namespace for creating C++ array wrappers that work faster for passing data to-from GPU or similar OpenCL devices.
* * * `ClArray<T>`: automatic buffer handling for C# and C++ arrays, used for computing with `ClNumberCruncher`
* * * `ClByteArray`: C++ byte array wrapper that can be used to initialize `ClArray<T>` or compute with `Cores`(explicit usage case)
* * * `ClFloatArray`: C++ float array wrapper that can be used to initialize `ClArray<T>` or copute with `Cores`(explicit usage case) 