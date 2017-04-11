Main project is to produce a 64-bit Cekirdekler.dll. Everything should be set to x64 code generation.

Main project also uses KutuphaneCL.dll(64 bit again) in run-time that is generated with a C++ sub-project in below repository:

https://github.com/tugrul512bit/CekirdeklerCPP

This C++ project needs same resources as any other OpenCL-Hello-World example. The libraries of OpenCL from graphics card drivers or SDKs.

Then, main project needs `System.Threading.dll` which is Microsoft's `Parallel.For` backwards compatibility libraries for .Net version 2.0. For now, project is usable with .Net versions 3.5+. Main repository contains these files(but not other dlls, which you generate after compiling Cekirdekler and CekirdeklerCPP).