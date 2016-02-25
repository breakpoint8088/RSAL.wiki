# Issues Common to All Platforms

## Custom Build Tools

### deviceberg

One of the biggest headaches in C++ is dealing with static objects in libraries.  The basic problem is this: by design, when linking with static libraries, C++ linkers only include symbols that are actually referenced.  Static symbols are not considered special for this purpose.  However, while the static symbols in a library are often not directly referenced by an application, the application generally does call library _functions_ which require these static symbols.  That, in turn, causes the static symbol to be linked to the program, and will cause its constructor, if any, to run.

Using those constructors-- or the constructors of a smaller, templated class used as a proxy-- to run self-registration functions is a common way of adding derived classes to a registry of known classes, and RSAL includes the ability to do this, using macros such as **RSAL_REGISTER_STATICALLY_LINKED_DRIVER(className)**.  Those macros create appropriate proxy types, and define a global, static instance of them.  The constructors for these objects register their proxied classes with the RSAL Device Registry.  The upshot of all this, for applications that directly include the RSAL source code, is that all device types defined are automatically known to the system, and no files serves as a "KnownTypes.h" that must include every single device type, and must be kept in sync as new devices are added.

Unfortunately, these static instance are, as explained above, not special.  By default, linking an application such as RIST with RSAL will fail to include these objects, because nothing references them.  This can be avoided by linking directly to the source code, but that of course defeats the point of using the library.

For the moment, the compromise is a custom pre-build step for RSAL that runs a small tool, **deviceberg**, which builds a temporary file, **deviceberg.tmp**.  The file has this name to remind you not to check it in to source control, and not to use it in any way in your own projects, but only when building RSAL itself.  It should be rebuilt every time a full build is run, or a new device has been added.  It identifies drivers, simulators, and emulators by scanning all of your source files for the various RSAL_REGISTER_..._LINKED... macros.  This prevents a need to write any new code or comments for the tool to find your functions, and leaves open the possibility that the tool can eventually be removed if a better mechanism can be found without requiring driver changes.

In the meantime, the output file consists of a C++ function, **RSALRegisterDevicebergTmp()**, that simply checks the address of all of the global proxy objects and throws an exception of any of these addresses is NULL.  That should never occur, but what this function "does" isn't really what it is "for"-- the function has to do some meaningful work to ensure that the symbol references to the static driver proxy objects do not get optimized out.  Provided that works, the references will make it into the linker, at which point both the proxy objects and the driver functions will be added to the application.  As a result of that, the proxy objects will exist in the application, their constructors will run prior to **main/WinMain/etc.**, and the drivers will be enumerable by the application.

# Building on Windows

## Available Configurations

## Usage of the C Run-Time Libraries is Dynamic for ALL Configurations

At this time, ALL build configurations of RSAL use the dynamic versions of the C Run-Time Libraries ("CRT").  This includes the "static" builds-- RSAL will be statically linked to your application, but you must still use the dynamic version of the CRT.  This may change in future versions; hopefully we can offer a FULLY static build that allows for applications that have NO DLL dependencies.

# Building on Linux

Linux builds are based on using autoconf, automake, and related tools.  At this time, these configuration files are still be created.
