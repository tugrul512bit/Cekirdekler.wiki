Using "event driven" and "driver controlled" pipelining is out of spec of OpenCL but seems to be working for Amd and Intel GPUs for now. When they are enabled(by adding a "true" boolean value as parameter to compute()), the API slices a region into N parts and reads/writes only that parts with clEnqueueRead/WriteBuffer commands per (sliced and offsetted)kernel. So multiple kernels read or write different regions of a buffer at the same time and accessing a buffer from multiple kernels concurrently(different queues) is undefined behavior and only seems to be working for tested GPUs and CPUs (Intel - Amd).

Driver - event pipelining page:

https://github.com/tugrul512bit/Cekirdekler/wiki/Pipelining

***