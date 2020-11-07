# Xcode Project Setup

*In case you need to reconfigure the Xcode project settings (i.e importing the files into a fresh Xcode project)*

### Homebrew
Install [Home Brew](https://brew.sh) (*If not already installed*)

### LLVM and OpenMp

Open a terminal and run: 
* `brew install llvm`
* `brew install libomp`

### Specify user-defined setting CC

* Navigate to *Build Settings -> Add Build Setting -> Add User-Defined Setting*
* Add CC setting with the value: `/usr/local/opt/llvm/bin/clang`

### Disable C/Objective-C

* Navigate to: Build Settings -> Enable Modules (C and Objective-C)
* Set this value to `NO`

### Update Library Search Paths

* Navigate to: *Build Settings -> Library Search Paths*
* Add value `/usr/local/opt/llvm/lib`

### Update Header Search Paths

* Find which version of `clang` you have installed. 
    * One way is by running the command: `ls /usr/local/opt/llvm/lib/clang`
    * You should have at least one subfolder with a version number (as of this writing mine is 11.0.0). 
* Navigate to *Build Settings -> Header Search Paths* 
* Add value `/usr/local/opt/llvm/lib/clang/{version}/include`
    * *where {version} is substituted with the version number from above (i.e 11.0.0)*

(This allows inclusion of headers provided by llvm, i.e omp.h, so that OpenMP can be used in Xcode)

### Compilation flag

* Navigate to *Build Settings -> Apple LLVM Custom Compiler Flags -> Other CFlags* 
* Add `-fopenmp` flag

(This compiles the executable with the -fopenmp flag - same as from the command line or makefile)

### Link OpenMP dynamically

* Navigate to `/usr/local/opt/llvm/lib/` and find the `.dylib` file for OpenMP 
    * (Possible files here are `libomp.dylib`, `libiomp5.dylib`, etc)

* Navigate to: *Build Phases -> Link Binary With Libraries*
* Drag the `.dylib` from the first step into this section (or use the `+` to add manually)


### Disable Library Validation

* Navigate to *Signing & Capabilities -> Hardened Runtime -> Runtime Exceptions*
* Check the box for `Disable Library Validation`
(Otherwise Xcode may block the library from linking)
