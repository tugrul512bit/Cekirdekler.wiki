# Cekirdekler Wiki
This is a two-project library. 
 
* First project is to have a C++ KutuphaneCL.dll file that is a 64-bit build for Windows.
* Second project uses KutuphaneCL.dll  (and Kernel32.dll of Windows for some array copy) to produce a Cekirdekler.dll which is 64-bit build too.

then you can use Cekirdekler.dll in your projects after adding it as a reference, copying it near the executable of your project(along with Kutuphane.dll). 

For now, it needs .Net 3.5 but can easily be changed to 2.0 compatible using 2 more dll files (System.Threading.dll and System.Threading.xml) from .Net framework(you can download it by searching for "Parallel.For" for .Net 2.0 dll).




