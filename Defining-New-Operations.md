Declaring new operations is trickier than defining functions because you not only need to define what the operation does (i.e. write a function), but also to describe which triplet of operands and operator should trigger that operation (e.g. NUM, +, NUM).

To describe these peculiarities the syntax is a little bit more tricky, and requires you to extend from the one of the 2 super class available for that:

1. Operation class
2. BaseOperation class

The difference between them is that the first one is simpler, and the second is faster. Beginners should start learning with the Operation class.

Also if you did not read how to [Define a new Function][functions] and about the [Basic Token Types][types] I suggest you read them first.

[functions]: https://github.com/bamos/cpp-expression-parser/wiki/Defining-New-Functions
[types]: https://github.com/bamos/cpp-expression-parser/wiki/Basic-Token-Types

### Declaring New Operations

The easier way to do it, is following the steps described in these 3 code snippets:

1. Describe how to operate it overwriting the exec() function::

   ```C++
   struct myOperation : public Operation {
     packToken exec(packToken left, std::string op, packToken right) {
       return left.asDouble() + right.asDouble();
     }
   } myOperation;
   ```

2. Describe which operands it will accept overwriting the getMask() function:

   ```C++
   struct myOperation : public Operation {
     const opID_t getMask() { return Operation::build_mask(REAL, REAL); }
     packToken exec(packToken left, std::string op, packToken right) {
       return left.asDouble() + right.asDouble();
     }
   // Make sure to declare a static instance of this class:
   } myOperation;
   ```

3. Initialize it on a Startup class:

   ```C++
   struct Startup {
     Startup() {
       OppMap_t& opp = calculator::default_opPrecedence();
       // Define its precedence (any number > 0 works for now):
       opp["+"] = 2;

       // Register it:
       opMap_t& opMap = calculator::default_opMap();
       opMap["+"].push_back(&myOperation);
     }
   } Startup;
   ```

On the 3° step you should declare the operator precedence for all operations together. The reason is that the operation precedence number of each operation only makes sense in comparison to the other operations. The number itself doesn't matter, but the fact the the operator "+" has less precedence than the operator "*" does matter.

Having said that, the smaller the number the greater is its precedence. So if you wanted to define the operator "*" to have more precedence than "+" you should set it to 0 or 1.

### Understanding the build_mask() function

The build_mask() arguments must be one of the existing types. You can see all of them on the code snippet below:

```C++
enum tokType {
  // Base types:
  // Note: The mask system accepts at most 29 (32-3) different base types.
  NONE, OP, VAR, STR, FUNC,

  // Numerals:
  NUM = 0x20,   // Everything with the bit 0x20 set is a number.
  REAL = 0x21,  // == 0x20 => Real numbers.
  INT = 0x22,   // == 0x20 + 0x1 => Integers are numbers.

  // Complex types:
  IT = 0x40,      // Everything with the bit 0x20 set is an iterator.
  LIST = 0x41,    // == 0x20 + 0x01 => Lists are iterators.
  TUPLE = 0x42,   // == 0x20 + 0x02 => Tuples are iterators.
  STUPLE = 0x43,  // == 0x20 + 0x03 => ArgTuples are iterators.
  MAP = 0x44,     // == 0x20 + 0x04 => Maps are Iterators

  REF = 0x80,

  ANY_TYPE = 0xFF
};
```

Most of them are explained on the [Basic Token Types][types] page. For the others:

1. NUM = 0x20
2. IT = 0x40
3. ANY_TYPE = 0xFF

These 3 values, are used when you want the left or the right token to be any of a set of tokens. For example, on the operation describe above where 2 real numbers are add, we could change the required types to:

```C++
const opID_t getMask() { return Operation::build_mask(NUM, NUM); }
```

If we did it the operation would accept integers or real operands.

The types IT refer to Iterable types, these are: `LIST`, `TUPLE` and `MAP`. If you want to define an operation that will rely on the fact that these 3 extend the Iterable interface, you could set its mask for `IT`.

Last, but not least, sometimes you want your operation to work with any operand on the left and/or the right side. To do that use the special meaning type: `ANY_TYPE`. It is useful for example for the operator `==` and `!=`. Since they work for every type anyway.

### Using the BaseOperation super class

When using the BaseOperation super class the only change is that the virtual exec() function you must overwrite works with a type that is normally hidden inside the library, the `TokenBase*` type. There are 2 advantages on doing it:

1. This is the native format the calculator uses within itself. So when you use the Operation class's exec() function you have the overhead of creating 2 temporary packTokens and destroying them right after the function returns.

2. The packToken protects you from managing memory for the `TokenBase*`. So when using the Operation super class if you would like to return the right or left Token as result of the operation, you won't be able to do that; What actually happens is that the original token is copied into the result one, and the original (left or right token) are deleted.

So to make your calculator as fast as possible you should use the BaseOperation super class as base for most of your operations.

To do it, there is just one extra rule: Delete the left and right tokens if and only if you are returning a valid result, i.e. if you will throw or return a NULL pointer don't delete these tokens yourself:

```C++
struct myOperation : public BaseOperation {
  const opID_t getMask() { return Operation::build_mask(REAL, REAL); }
  TokenBase* exec(TokenBase* left, const std::string& op, TokenBase* right) {

    if (left->type == REAL && right->type == REAL) {
      // The Token<double> type inherits from TokenBase and is the
      // default type used for REAL tokens:
      double dleft = static_cast<Token<double>*>(left)->val;
      double dright = static_cast<Token<double>*>(right)->val;
      delete left;
      delete right;
      return dleft + dright;
    } else {
      return 0;
    }
  }
// Make sure to declare a static instance of this class:
} myOperation;
```