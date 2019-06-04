The following software has been successfully used to compile Equalizer APO.

1. Visual Studio Community 2013. Visual Studio 2015 is not used to compile Equalizer APO because it introduces changes to the C runtime library that make simple redistribution by bundling the DLLs much harder. The newer versions of Visual Studio already include the Windows Kit 8.1 or 10, so the installation of the WDK is no longer necessary.

2. libsndfile. There are installers for the 64 and 32 bit version, so no need to compile from source. Has to be installed to C:\Program Files\libsndfile and C:\Program Files (x86)\libsndfile, respectively.

3. FFTW. The prebuilt 64/32 bit archives have to be extracted to C:\Program Files\fftw3 and C:\Program Files (x86)\fftw3, respectively. As mentioned on the linked page, the import libraries have to be created using the lib program of Visual Studio.

4. muParserX 3.0.1. Unfortunately, there are no prebuilt files, so compilation from source is needed. The source code has to be compiled to a static library muparserx.lib (muparserxd.lib for debug build) and the include and library path has to be added via a user property page. Please note that the version has to be 3.0.1 as an important feature was removed in 3.0.2 (semicolon). As version 3.0.1 is no longer available, it is now attached to this page including prebuilt static library files for MSVC2013. The zip file has to be extracted to C:\Program Files.

5. TCLAP. As this is a template library, only the source is needed, which will be compiled into the application. The downloaded tar.gz file has to be extracted to C:\Program Files. This library only used in the Benchmark application.

6. Qt. The current 32 and 64 bit versions for MSVC2013 should be installed to C:\Qt. Qt Creator is used instead of Visual Studio as IDE. The prebuilt versions can be used for development although Equalizer APO ships with custom-built variants with reduced dependencies. Currently only needed to build the Configuration Editor (nowadays the archives versions are needed, as only they support VS2013).

7. NSIS. Needed to create the installer. Additionaly, the plugins NSISpcre and AccessControl are needed.