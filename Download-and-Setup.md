1. Clone or download it from the [official github repo][bamos-repo] into your project's folder:

[bamos-repo]: https://github.com/bamos/cpp-expression-parser

  ```bash
  git clone https://github.com/bamos/cpp-expression-parser.git exp-parser
  ```

2. Compile it using `make`:

  ```bash
  $ cd exp-parser
  $ make release
  ```
  
  This will create the `core-shunting-yard.o` and `builtin-operations.o` binaries.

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
  $ g++ -I./exp-parser your_code.cpp exp-parser/{core-shunting-yard.o,builtin-operations.o}
  ```

  If you want to write your own operations and functions, you should compile using only the core binary file:

  ```bash
  $ g++ -I./exp-parser your_code.cpp exp-parser/core-shunting-yard.o
  ```

  When using this second option it's advisable to make a copy of `builtin-operations.cpp` into your own project instead of writing all your operations from scratch. That way you can customize only what you need, saving some work.

  Also note that this library with no defined operations is not useful, so you must define a set of operations somewhere
  or use the built-in ones.