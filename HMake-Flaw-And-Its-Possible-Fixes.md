## A Brief Introduction

HMake, as of writing, is the only build system in the market to support C++20 header-units.
It makes them available through a very concise API.
Further, it provides header-files to header-units drop-in replacement.
Which makes it extremely easy to switch to header-units,
and then to C++20 modules.
Once hmake.cpp is written,
very little to no editing of the hmake.cpp is needed to switch from conventional
build to C++20 modules.
Recently, speed issues were fixed making it very scalable.

However, HMake has a big limitation.

## The Limitation

HMake works by first scanning all source-files,
during which it establishes dependencies between them,
then it topologically sorts and then builds them.
But during the scan process, the header-units the file is importing are not supplied to the compiler.
That is because HMake does not know these header-units beforehand and
is doing this scanning process to find this out.
The consequence is that the macros imported from other header-units cannot be used
to dictate header-files inclusion.
This is the limitation of the only compiler supported for modules in HMake at the moment, MSVC.
During the scan process, it does not take into account the header-units.
It just ignores
them. [link](https://developercommunity.visualstudio.com/t/scanDependencies-does-not-take-into-acc/10029154?q=header+unit&page=1)
But even if it gets fixed in the compiler,
it won't be supported in the HMake.

Without sacrificing the ease of use of header-units,
it is a difficult problem to fix.
Following are a few solutions compared.
None of these is very difficult to implement in HMake.

## Possible Solutions

### 1)

This solution assumes that if the imported header-unit is not supplied during the
scanning phase, the compiler just ignores it and continues,
which is the current behavior of the MSVC.
The first solution is what is the current solution that all macros that
could impact header-unit inclusion down the road be supplied through
the build-system command line.
A big hideous downside is that no diagnostic will be reported by any tool if
this limitation is crossed.
Another downside is that changing such macros will cause the rebuild of the
whole target instead of a select few files.
HMake design allows the hmake.cpp to be written once,
and very few changes are needed after that e.g. for adding or deleting new files.
This might be a bit tedious if the user has a lot of such macros, and they have to
change the hmake.cpp often.

### 2)

The limitation is that HMake cannot know the header-units before the scan phase.
But if the user supplies such information in the configuration file for header-units,
there needs to be no scan phase of the header-units.
The only downside is that could be very tedious for the user.
They will need to supply every consumer relationship of the header-unit.
If the user wants to import a new header-unit in the module,
not only do they need to specify the import in the module file,
but also in the configuration file.
It is easy to implement in HMake, however.
HMake was going to support this anyway as
this allows for the consumption of prebuilt libraries shipped with
modules / header-units ifc files which is not possible at the moment.

I am not sure, but, a variant of this could be that IDE intellisense establishes dependencies,
and then writes a JSON file in the build-dir with this information.
HMake reads this JSON file to establish the dependency relationships instead of
scanning the module files.

### 3)

Earlier, the link to the issue was given that MSVC does not consider header-units
during the scan phase.
What should be the correct behavior of the compiler if
an import is not supplied on the command-line.
I think it should exit at that point with an error code returned.
It would be better if the error code is the same across the compilers.
The resulting smrules file should only have the missing header-unit in the requires array.
Or it can be outputted on the stderr.
Anyway, HMake realizes that an error of missing ifc file has happened.
It reads the smrules file requires key or the stderr to
figure out what header-unit was missing from the command-line.
Then it first scans and builds that header-unit.
Then it redo the scanning but this time also provides the ifc file on the command-line.
Supposedly, if another header-unit is imported by the module file but
is not given on the command-line, then first that header-unit will be scanned,
then that header-unit's dependencies scanned and built,
then the header-unit itself will be built,
and now both of the header-units will be provided to the scanner.
It scans until no further header-unit is missing from the command-line
and the scanning successfully completes.

The only downside of this approach is that scanning needs to happen again and again.

### 4)

As we saw that scanning is problematic in the above solution.
This could be avoided by integrating a scanner in HMake itself.
And by building pause and resume capability in the scanner.
So scanner stops at a line number.
Then the header-unit specified on that line is scanned and built first,
then the header-file is provided to the scanner, and it is resumed from that point.
Please notice that the text file is provided not the ifc file
as the ifc file is compiler specific.

Scanning is faster now for the following reasons:

1) It is resumed from the same location.
   As the scanner has the state saved it does not need to go from the start.
2) By avoiding the process setup costs of invoking the compiler again and again.

There are multiple open-source implementations now like GCC and Clang.
One of these could be integrated with HMake
and the additional capability of pause and resume could be added to it.

One issue however is to ensure that predefined macros provided to the scanner
are same as otherwise would have been provided by the compiler.
These macros change based on flags such as /std:c++17.
But HMake has enum based property alternative which can be used instead, so,
HMake can keep a record of what macros to provide based on these properties.
Another issue is that few compilers might have extensions built in the preprocessor.
The scanner however may not take into account these extensions.

### 5)

Instead of an executable, the compiler could be a shared-library.
Or there could be a separate driver supporting the functionality described here.
Compilation pause and resume capability needs to be built into the compiler.
HMake loads this driver dll or the compiler dll.
Now it calls the following symbols ```newCompile``` and ```resumeCompile```.

```cpp
// Those char pointers that are pointing to the path are whcar_t* in-case of Windows
struct CompileOutput
{
    // if (!completed && !errorOccurred), then pointer to the compiler state to be preserved by the build-system, else
    // nullptr
    void *compilerState;

    // if (completed || errorOccurred), then compiler output and errorOutput, else nullptr
    const char *stdout;
    unsigned long long stdOutSize;

    const char *stderr;
    unsigned long long stderrSize;

    // if (!completed && !errorOccurred), then if the compiler is waiting on a header-unit compilation, pointer to
    // header-unit path, else nullptr
    const char *ifcFileOrHeaderUnitPath;
    unsigned long long ifcFileOrHeaderUnitPathSize;

    // if (!completed && !errorOccurred), then if the compiler is waiting on a module compilation, pointer to
    // module-name, else nullptr
    const char *objectFileOrModuleName;
    unsigned long long objectFileOrModuleNameSize;

    // if completed == true, then the logicalName of exported module if any.
    const char *logicalName;

    // Following is array size, the next is array of header-file path pointer, the next is array of header-file path
    // size. These values are assigned if completed == true, else nullptr.
    unsigned long long headerIncludesCount;
    const char **headerIncludes;
    unsigned long long *headerIncludeSize;

    // true if compilation succeeded, false otherwise
    bool completed;

    // true if an error occurred
    bool errorOccurred;
};

struct File
{
    const char *ptr;
    unsigned long long size;
};

CompileOutput newCompile(const char *compileCommand, unsigned long compileCommandSize,
                         File (*getFileContents)(const char *filePath, unsigned long filePathSize));
CompileOutput resumeCompile(void *compilerState, const char *ifcFile, unsigned long ifcFileSize,
                            File (*getFileContents)(const char *filePath, unsigned long filePathSize));
```

The compiler calls ```newCompile``` function passing it the
compile-command pointer for the module file.
The compile command, however, does not include any dependencies.
If the compiler sees an import of a module, it sets the ```objectFileOrModuleName``` pointer
to the required module name and sets the value of ```objectFileOrModuleNameSize``` to the
size of the module name string of the ```CompileOutput``` return value.
Same is the case for header-units but as mentioned in declaration,
different symbols are used.
The build-system now will preserve the ```compilerState``` and
will check if the required file is already built, or it needs to be built, or it is being built.
Only after the file is available,
the build-system will call ```resumeCompile``` function passing it the pointer to
the ifcFile and the size of the ifcFile.
```resumeCompile``` is called until file has no dependency not provided and the compilation
succeeds.
Another argument ```getFileContents``` is passed to both of these functions.
This argument is used by the compiler to get file contents of any file instead of reading itself.
This means that a file does not get read twice for different compilations.
As compilation completes, build-system will write ifc and object files to the memory as-well.

This solution does not have the drawbacks of the above solution with the added
advantages that:

1) Files are directly compiled instead of being scanned first before compilation.
2) Build-system keeps the files in the cache.
   As build-systems spend a lot of time reading from disk,
   an often used technique to improve speed is to launch more
   threads than supported by hardware.
   But this might not be an effective solution anymore as building modules is not
   embarrassingly parallel.

## Conclusion

2 will be implemented in HMake.
The implementation of 3,4,5 will be contingent on compiler behavior and
adoption of these recommendations.
















