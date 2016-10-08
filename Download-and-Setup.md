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
  
  This will create the `core-shunting-yard.o` and `operations.o` binaries.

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
  $ g++ -I./exp-parser your_code.cpp exp-parser/{core-shunting-yard.o,operations.o}
  ```