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
Since C++ does not have a garbage collector, it would make things a bit more complicated to make sure the entities and components are destroyed correctly. In ecstasy, Entities are pooled by default, while components are created using new/delete. In the long run, I'd like to replace it with placement new.