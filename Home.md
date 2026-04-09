Welcome to the Multi-Utility-Calculator-Application-Using-Dynamic-Linking-in-C 
# Linux commands to create library files
## Linux command to create exe file from .c file
<pre> $ gcc -fPIC -c Arithmatic.c  -o arithmatic.o </pre>
<pre> $ gcc -fPIC -c Currency.c  -o currency.o </pre>
<pre> $ gcc -fPIC -c Distance.c  -o distance.o </pre>
<pre> $ gcc -fPIC -c NumberSystems.c  -o numbersystems.o </pre>
<pre> $ gcc -fPIC -c weight.c  -o weight.o </pre>

## Linux command to create dynamic library file from exe (.o) file
<pre> $ gcc -shared -o libarith.so arithmatic.o </pre>
<pre> $ gcc -shared -o libcurr.so currency.o </pre>
<pre> $ gcc -shared -o libdist.so distance.o </pre>
<pre> $ gcc -shared -o libnumsys.so numbersystems.o </pre>
<pre> $ gcc -shared -o libwght.so weight.o </pre>
