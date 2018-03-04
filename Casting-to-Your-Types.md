### Making it easy to cast to your type

When working with built-in types it is very convenient to be able to cast a packToken to some type,
e.g.: `packToken(10).asDouble()`, however, when working with your own types this would not work.

To fix it you may specialize the template function `packToken::as<T>()` and then use it like this:

```C++
myType& t = some_pack_token.as<myType>();
```

To do this you just need to add the specialization to the files where your myType is declared:

In `my_type.h`:

```C++
class myType { ... };

template<> myType& packToken::as<myType>() const;
```

In `my_type.cpp`:

```C++
template <>
myType& packToken::as<myType>() const {
  if (base->type != MY_TYPE_CODE) {
    throw bad_cast(
        "The Token is not a myType!");
  }
  return *static_cast<myType*>(base);
}
```