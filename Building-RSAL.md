## Custom Build Tools

### deviceberg

One of the biggest headaches in C++ is dealing with static objects in libraries.  The basic problem is this: by design, when linking with static libraries, C++ linkers only include symbols that are actually referenced.  Static symbols are not considered special for this purpose.  However, while the static symbols in a library are often not directly referenced by an application, the application generally does call library _functions_ which require these static symbols.  That, in turn, causes the static symbol to be linked to the program, and will cause its constructor, if any, to run.

Using those constructors-- or the constructors of a smaller, templated class used as a proxy-- to run self-registration functions is a common way of adding derived classes to a registry of known classes, and RSAL includes the ability to do this, using macros such as **RSAL_REGISTER_STATICALLY_LINKED_DRIVER(className)**.  Those macros create appropriate proxy types, and define a global, static instance of them.  The constructors for these objects register their proxied classes with the RSAL Device Registry.  The upshot of all this, for applications that directly include the RSAL source code, is that all device types defined are automatically known to the system, and no files serves as a "KnownTypes.h" that must include every single device type, and must be kept in sync as new devices are added.

Unfortunately, these static instance are, as explained above, not special.  By default, linking an application such as RIST with RSAL will fail to include these objects, because nothing references them.
