## No ComponentMappers
ComponentMappers in Ashley where created to avoid the costly call to ComponentType.getFor(Class).
In C++ it's possible to avoid this completely by using template functions, which do all the work during compile time.
So not having these ComponentMappers is not slower in ecstasy. It's just easier to use, and could even be faster:

```cpp
entity->get<PositionComponent>();
```

## Signal11 vs Ashley Signals & Event Listeners

I've come across this neat article about a good C++11 signal system:
[Performance of a C++11 Signal System](https://testbit.eu/cpp11-signal-system-performance/)
This allows for a bit more flexible signals than the ones Ashley provides.
I've replaced all occurences of the old `Signal` and `EventListener` with a slightly modified version of [this cleaned up version](https://github.com/amc522/Signal11) of the article.

## Pooling
C++ does not have garbage collector, but memory allocation is still costly. Instead of using pools like Ashley, ecstasy allocates memory in blocks using a custom MemoryManager. You can supply your own if you feel the built-in is not good enough.