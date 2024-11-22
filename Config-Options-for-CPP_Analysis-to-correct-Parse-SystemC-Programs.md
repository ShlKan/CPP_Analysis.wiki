CPP_Analysis depends on `clang -cc1`. However, the `-cc1` option does not automatically include the necessary libraries, such as libc++. Correctly setting the included paths for the libraries is the prerequisite for running CPP_Analysis.

Let's first have a look at an example. Assume we have written a syntax and semantics correct c++ source file: `main.cpp`. Using default clang to compile it, we can write `clang++ [some additional include files] main.cpp`.

Now we are only interested in the front-end `-cc1`, we cannot just write `clang -cc1 [some additional include files] main.cpp`. It will report parsing errors because `main.cpp` uses standard libraries but the header files of standard libraries are not by default included by `-cc1`.

The way to decide how to configure the include paths, can be found at [I run clang -cc1 ... and get weird errors about missing headers](https://clang.llvm.org/docs/FAQ.html)

To summarize it, 
Step 1: run `clang -### -c main.cpp`. This command will generated to corresponding `cc1` options
Step 2: copy the necessary options from Step 1 to CPP_Analysis

I work on macos, for me, the important option `-fgnuc-version=4.2.1` should be included.
Other options:

1. "-internal-isystem /Users/shuanglong/Tools/llvm-test/bin/../include/c++/v1"
2. "-internal-isystem /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/usr/local/include"
3. "-internal-isystem /Users/shuanglong/Tools/llvm-test/lib/clang/20/include"
4. "-internal-externc-isystem Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/usr/include",
5. "-xc++"


**SystemC Include Header Options**

1. Firstly, we should include SystemC header files.
2. Secondly, add the following option `-fcxx-exceptions`, as SystemC code use try and throw.




