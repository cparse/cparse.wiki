## For Linux Users

1. Clone or download it from the [official github repo][official-repo] into your project's folder:

[official-repo]: https://github.com/cparse/cparse

  ```bash
  git clone https://github.com/cparse/cparse.git cparse
  ```

2. Compile it using `make`:

  ```bash
  $ cd cparse
  $ make release
  ```
  
  This will create the `core-shunting-yard.o` and `builtin-features.o` binaries.

3. Write your code including the shunting-yard header file:

  ```C++
  // your_code.cpp
  #include <iostream>
  #include "./shunting-yard.h"

  int main() {
    std::cout << calculator::calculate("'Hello ' + 'World'") << std::endl;
  }
  ```

4. Compile your project including these 2 binaries and its headers:
  
  ```bash
  $ g++ -I./cparse your_code.cpp cparse/{core-shunting-yard.o,builtin-features.o}
  ```

  If you want to modify existing builtin functions and operations please see the topic:
  [Overwritting the built-in functions and operations][builtin-features].

[builtin-features]: #overwritting-the-built-in-functions-and-operations

## For Visual Studio/Windows Users

1. Clone or download it from the [official github repo][official-repo] into your project's folder:

[official-repo]: https://github.com/cparse/cparse

  ```bash
  git clone https://github.com/cparse/cparse.git cparse
  ```

2. Include the core files into your project:

* `cparse/shunting-yard.cpp`
* `cparse/packToken.cpp`
* `cparse/functions.cpp`
* `cparse/containers.cpp`

3. Write your code including the shunting-yard header file and the optional `builtin-features.inc` file:

  ```C++
  // your_code.cpp
  #include <iostream>
  #include "./cparse/shunting-yard.h"
  #include "./cparse/builtin-features.inc"

  int main() {
    // Initialize it only once:
    cparse_startup();

    std::cout << calculator::calculate("'Hello ' + 'World'") << std::endl;
  }
  ```

4. Compile your project it should just work.

## Overwritting the built-in functions and operations:

If you just want to add new functions alongside the built-in ones this step is not required.

This topic will explain how to erase/replace/modify existing functionalities to make sure your
programming language has only the functions you want in it.

So, if you want to modify the existing set of operations and functions, you should:
  
* Not include the `builtin-features.inc` file or the `builtin-features.o` binary.
* Copy the directory `cparse/builtin-features/` and the file `cparse/builtin-features.inc` to your project
* Edit your copy of the `builtin-features.inc` to include the files from your copy of the
  `builtin-features/` directory.
* Edit any files in your copy of `builtin-features/` directory to match your needs

