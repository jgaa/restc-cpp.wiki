At the moment, I am only testing with 64 bit builds for Windows. If you <i>really</i> need 32 bit Windows builds, please open an issue. The compilers supported under Windows is Visual Studio 2015, Update 3 and Visual Studio 2017.

# Dependencies
For a full build with all the features enabled, you need to provide the following libraries, built for windows.
- boost libraries
- zlib
- openssl

Microsoft has failed fundamentally in providing a sane environment 
for 3rd party libraries. As a result, there is no best practice 
or common way of dealing with this under Windows. While lots and lots of projects
depends on boost, zlib and openssl, each developer or team has to download
the sources and compile them themselves, and then do the patchwork to
make other third party libraries find them. Some projects tries to 
lessen the burden on developers by embedding their dependencies as 
git sub-modules or blobs. However, as this may introduce <i>different</i>
versions of, say zlib or openssl, in large projects where several 
libraries does this, I have chosen not to add to the confusion. You 
have to take responsibility for compiling the latest openssl and zlib
(for security reasons), and make sure that restc-cpp finds, uses and
links with these libraries. And if you use other libraries in your project
that also depends on zlib or openssl, you must make sure that these also
use the same zlib and openssl.

# Building restc-cpp and its tests

I have provided example scripts to show how to build the project
- build_externals_vc2015.bat
- build_externals_vc2017.bat
- build_vc2015.bat
- build_vc2017.bat

Please modify build_vc*.bat to specify where your local buils for zlib, openssl and boost are.

I have a [section](https://github.com/jgaa/doc) where I document how I build these libraries under Windows. 