TokenMaps are simple and yet powerful structures. This page is an advanced guide on what a TokenMap can do.
To see the basic features of the TokenMap (those who are really important) make sure to read the [Basic Containers][containers] page before this one.

[containers]: https://github.com/VinGarcia/cpp-expression-parser/wiki/Basic-Containers

### TokenMaps and Prototypes

The TokenMap class is the core key-value container used by the calculator class and it has interesting property: Every TokenMap has a pointer to a parent TokenMap, except for those on the top of the hierarchy.

The default TokenMap constructor will set `TokenMap::base_map()` as its base Object. While the default GlobalScope (which is a subclass of TokenMap) constructor will set `TokenMap::default_global()` as its base class, thus the only difference between these 2 classes.

For those used to program in JavaScript this concept will fit with ease, the parent TokenMap is the prototype of that map as it is on JavaScript. For those not used to JavaScript, having a parent map means that if I try to search for a key "my_key" on map that doesn't have this key-value pair, it will first search on this map, fail, and then search on the parent map, and it goes on until there is no more parent maps to search. So to better illustrate this concept:

```C++
TokenMap Top;
Top["name"] = "top";
Top["x"] = 10;

TokenMap Middle = Top.getChild();
Middle["name"] = "middle";
Middle["y"] = 20;

TokenMap Bottom = Middle.getChild();
Bottom["name"] = "bottom";
Bottom["z"] = 30;

cout << Bottom["name"] << ", "
     << Bottom["x"] << ", "
     << Bottom["y"] << ", "
     << Bottom["z"] << endl;

/* Result:
 * bottom, 10, 20, 30
 */
```

It is also important to notice that setting values on child objects won't affect the parent objects attributes, instead it will only hide them behind a more local definition. e.g.:

```C++
Bottom["x"] = 1;
Bottom["y"] = 2;

cout << Top["x"] << " vs " << Bottom["x"] << endl;
cout << Middle["y"] << " vs " << Bottom["y"] << endl;

/* Result:
 * 10 vs 1
 * 20 vs 2
 */
```

On these examples, its easy to see that a prototype hierarchy works much like class inheritance hierarchy, with the differences that:

- There are no constructors
- No private attributes
- And that parent attributes might be changed at any time

### Using TokenMaps to Manage Namespaces

Since the namespace of every expression evaluation is given by a TokenMap it is easy to manage more local scopes as child scopes, and more global scopes as parent scopes.

For instance when you declare a GlobalScope instance, its parent will be the `TokenMap::default_global()` scope. On this scope it is written all the builtin functions and variables, so you can use it.

Now there is a tricky part: Inside an expression maps work much like they do on C++ code, except when you are trying to make an assignment on a variable declared on the parent scope.

```C++
TokenMap Global;
TokenMap Local = Global.getChild();

calculator::calculate("x = 10", Global);
calculator::calculate("x = -10", Local);
```

In this particular case, when you define a variable on the parent scope, then make assignment to it on the most local scope, the original value will be overwritten by the new one. This is the default behavior on most programming languages. The only way to make sure you won't overwrite a global variable is to explicit declare a local variable before making the assignment.

Having said this, there is a builtin protection for variables on the `TokenMap::default_global()` scope. Since most users will never know what variables exist in global scope, allowing them to be overwritten by accident would be a liability. For that reason, the calculator explicit check it the referred variable on the assignment belong the the default global scope, and in that case only it will not overwrite the original value.

This behavior may seem strange, but if it was different would certainly cause unpleasant surprises for our users. You now might be thiking: "What if I want to change a variable on the global scope?", well there are 2 solutions for that:

1. You might add a key-word `global` to the global scope, e.g.:
 
  ```C++
  TokenMap::default_global()["global"] = TokenMap::default_global();
  ```

  This way an user could explicitly overwrite or even erase any variable he wants on the global scope:
  
  ```C++
  GlobalScope vars;
  calculator::calculate("global.exp = None", vars);
  calculator::calculate("global.pop('abs')", vars);
  ```

2. The second solution is in the case where you don't really want to overwrite the default_global scope,
   only to have global variables you declared your self, in this case there is not a real problem, just
   use a child from the default global scope as a custom unprotected global scope, e.g.:
   
   ```C++
   GlobalScope my_global;
   TokenMap my_local = my_global.getChild();
   calculator::calculate("x = 10", my_global);
   calculator::calculate("x = 20", my_local);
   cout << my_global["x"] << endl; // 20
   ```

   The final user will see no difference, and will not be exposed to the risk of overwriting
   a global variables by accident.

### Defining Custom Prototypes

Prototypes are very useful. They allow a parent object to define a set of functions and attributes that will be accessible to all its child objects. But as JavaScript users know, they can do much more.

There a few features for supporting prototypical inheritance, for instance all functions have access to a `this` pointer, allowing them to make changes on the TokenMap that contains them, and we also provide the functions `extend()` and `new()` that attempt to make prototypes to look more like classes.

While the `extend(my_map)` function will return a child of `my_map`, `new(my_map)` will return a child of `my_map`, and if `my_map` has a function named `__init__` it will be used as a constructor on the newly created TokenMap.

A future work will provide a way to define functions inside an expression, and consequently it will be easy to define functions inside a TokenMap making them as powerful as JavaScript Objects.