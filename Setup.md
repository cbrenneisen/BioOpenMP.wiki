# Xcode Project Setup

*In case you need to reconfigure the Xcode project settings (i.e importing the files into a fresh Xcode project)*

### Homebrew
Install [Home Brew](https://brew.sh) (*If not already installed*)

### LLVM and OpenMp
Open a terminal and run: 

`brew install llvm`

`brew install libomp`

### Specify user-defined setting CC

*Build Settings -> Add Build Setting -> Add User-Defined Setting*

Add CC setting with the value: `/usr/local/opt/llvm/bin/clang`


### Disable C/Objective-C

Build Settings -> Enable Modules (C and Objective-C) select: NO

### Update Library Search Paths

Build Settings -> Library Search Paths -> Add value `/usr/local/opt/llvm/lib`

### Update Header Search Paths

First, find which version of `clang` you have installed. One way is by running the command:

`ls /usr/local/opt/llvm/lib/clang`

You should have at least one subfolder with a version number (as of this writing mine is 11.0.0). 

Now go to:

Build Settings -> Header Search Paths -> Add value `/usr/local/opt/llvm/lib/clang/{version}/include`

*where {version} is substituted with the version number from above (i.e 11.0.0)*

(This allows inclusion of headers provided by llvm, i.e omp.h, so that OpenMP marks can be used in Xcode)

