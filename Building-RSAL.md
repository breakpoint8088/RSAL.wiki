# Details and Issues Common to All Platforms

## Common Characteristics

_All_ configurations of RSAL:
* require compilers that comply with the C++11 specifications
* require the Boost core and Boost.ASIO libraries
* include Unicode support
* are multi-threaded

As a result, RSAL _always_ needs to be linked with supporting libraries that likewise support Unicode and multi-threading.

## Custom Build Tools

### deviceberg

Please be aware that RSAL uses a custom build tool known as [deviceberg](deviceberg), which runs as the first step in a full build, to solve a self-registration issue that simplifies writing and maintaining driver code.  If you are going to be creating your own device drivers, simulators, or emulators, you should read the overview of its purpose and function.

# Building on Windows

## Available Configurations

## Usage of the C Run-Time Libraries is Dynamic for ALL Configurations

At this time, ALL build configurations of RSAL use the dynamic versions of the C Run-Time Libraries ("CRT").  This includes the "static" builds-- RSAL will be statically linked to your application, but you must still use the dynamic version of the CRT.  This may change in future versions; hopefully we can offer a FULLY static build that allows for applications that have NO DLL dependencies.

# Building on Linux

Linux builds are based on using autoconf, automake, and related tools.  At this time, these configuration files are still be created.
