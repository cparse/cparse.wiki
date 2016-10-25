# Expression Parser • [ ![Build Status] [travis-image] ] [travis] [ ![License] [license-image] ] [license]

[travis-image]: https://travis-ci.org/bamos/cpp-expression-parser.png?branch=master
[travis]: http://travis-ci.org/bamos/cpp-expression-parser

[release-image]: http://img.shields.io/badge/release-0.2.1-blue.svg?style=flat
[releases]: https://github.com/cmusatyalab/openface/releases

[license-image]: http://img.shields.io/badge/license-MIT-blue.svg?style=flat
[license]: LICENSE.mit

This project provides a powerful expression parser capable of serving as a core engine for building a programming language. For those interested only in a simple expression parser the calculator class does the job and is quite easy to use.
The main parser follows Dijkstra's [Shunting-yard algorithm](http://en.wikipedia.org/wiki/Shunting-yard_algorithm),
and modifies [Jesse Brown's original code]
(http://www.daniweb.com/software-development/cpp/code/427500/calculator-using-shunting-yard-algorithm).

*This project was developed by [Brandon Amos](http://bamos.github.io) and Vinícius Garcia.*

## An Engine for Programming Languages

This project was developed with 3 guidelines: Keep it simple, clean and organized. As it grew more and more it was becoming a more complete tool as to support the development of modern programming languages. Currently the library is (almost) fully customizable and easy to use.

It's not only a powerful parser it is an Engine providing:

1. Global variables, local variables and general scope management
2. Generic data containers (List and Map)
3. A built-in garbage collector with reference counting.
4. Fully customizable set of operations, functions, types and reserved words.

To know more about it check the links below:

* [Download and Setup][setup]
* [Getting Started][tutorial] - basic tutorial
* [Examples][examples] - how to build your own programming language
* Reference section - all the details (under construction)

[jspy]: https://github.com/VinGarcia/jSpy
[setup]: ./Download-and-Setup
[tutorial]: ./Getting-Started
[examples]: ./Examples
[reference]: reference.com

## Mathematical parser:

If all you need is a mathematical parser, the example bellow shows how it works. The built-in operations are sane and will probably satisfy most things you may need.

```C++
#include <iostream>
#include "shunting-yard.h"

int main() {
  TokenMap vars;
  vars["pi"] = 3.14;
  std::cout << calculator::calculate("-pi+1", vars) << std::endl; // 2.14
  std::cout << calculator::calculate("b = 0.14", vars) << std::endl; // 0.14
  std::cout << calculator::calculate("pi-b == 3", vars) << std::endl; // 1 (true)
  std::cout << calculator::calculate("sqrt(4) + 3**2 == 11") << std::endl; // 1 (true)
  
  return 0;
}
```