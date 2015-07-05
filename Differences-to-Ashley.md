## No ComponentMappers
ComponentMappers in Ashley where created to avoid the costly call to ComponentType.getFor(Class).
In C++ it's possible to avoid this completely by using template functions, which do all the work during compile time.
So not having these ComponentMappers is not slower in ECS-tasy. It's just easier to use, and could even be faster:

```cpp
entity->get<PositionComponent>();
```

## Signal11 vs Ashley Signals & Event Listeners

I've come across this neat article about a good C++11 signal system:
[Performance of a C++11 Signal System](https://testbit.eu/cpp11-signal-system-performance/)
This allows for a bit more flexible signals than the ones Ashley provides.
I've replaced all occurences of the old `Signal` and `EventListener` with a slightly modified version of [this cleaned up version](https://github.com/amc522/Signal11) of the article.

Currently the only drawbacks are:
* If you connect to a signal within its emit phase, the new listener will be called during that emit as well. 
* There is currently no way to set a priority for a listener

I'll try to find a workaround for these issues.

## PooledEngine by default
Since C++ does not have a garbage collector, it would make things a bit more complicated to make sure the entities and components are destroyed correctly. And since it's generally a good idea to pool entities and components, `Engine` will be a `PooledEngine` by default.