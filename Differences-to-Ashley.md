## No ComponentMappers
ComponentMappers where created to avoid the costly call to ComponentType.getFor(Class)
In C++ it's possible to avoid this completely by using template functions, which do all the work during compile time.
So not having these ComponentMappers is not slower in ECS-tasy. It's just easier to use:

```cpp
entity->get<PositionComponent>();
```

## Signal11 vs Ashley Signals & Event Listeners

todo...

## PooledEngine by default
Since C++ does not have a garbage collector, it would make things a bit more complicated to make sure the entities and components are destroyed correctly. Therefore Engine will be a PooledEngine by default.