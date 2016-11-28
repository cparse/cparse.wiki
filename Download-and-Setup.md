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

  If you want to write your own operations and functions, you should compile it using only the core binary file:

  ```bash
  $ g++ -I./cparse your_code.cpp cparse/core-shunting-yard.o
  ```

  When using this second option it's **strongly advisable** to make a copy of **`builtin-features.cpp`** into your own project instead of writing all your operations from scratch. That way you can customize only what you need, saving a *lot* of work.

  Also note that this library with no defined operations is not functional and can not evaluate anything.
  When using this option you must either define a set of operations on your code or use copy and edit the built-in ones.