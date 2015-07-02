In games where entities are constantly created and destroyed memory (de)allocation might become a problem. Imagine a space shooter where ships are firing projectiles at very high rates and explosions come and go rather fast. There is no need to allocate new memory every time.

Luckily enough, ECS-tasy has been designed with both ease of use and performance in mind. It features a very convenient [pooling system](http://en.wikipedia.org/wiki/Object_pool_pattern) which will solve this problem without too much hassle.

### PooledEngine

First of all, you have to use the [`PooledEngine`](#) class instead of the regular `Engine` one. This class adds both entity and component pooling.

The `PooledEngine` constructor is the right place to pass in our pools configuration.

```cpp
PooledEngine engine(entityPoolInitialSize,
					   entityPoolMaxSize,
					   componentPoolInitialSize,
					   componentPoolMaxSize);
```

Each component class will have a dedicated pool with the specified configuration.

### Pooled entities

Instead of instantiating entity objects manually, we now have to do so through our`PooledEngine`.

```cpp
Entity *entity = engine.createEntity();
```

Calling `engine.removeEntity()` puts the entity back into the pool. After returning an entity to the pool, its id will be set to `0`. Valid entities will always have a non zero id.

```cpp
if (entity->getId() > 0) {
	// Entity is valid
}
```

### Pooled components

Your components now need to extend the `Component` class, implement the `Poolable` interface and have a default constructor. This allows them to reset their state after they have been used.

```cpp
struct PositionComponent : public Component<PositionComponent>, public Poolable {
	float x = 0.0f;
	float y = 0.0f;
	void reset() override {
		x = y = 0;
	}
};
```

Component instances are also obtained from the engine.

```cpp
PositionComponent *position = engine.createComponent<PositionComponent>();
```

Components will automatically be returned to their pools once they are removed from their entity. Similarly, entities are returned to the entity pool once they have been removed from the engine.

### Cleaning up

It is possible to remove all unused components and entities from their pools whenever you want to.

```cpp
engine.clearPools();
```

It might be the advisable way of doing things depending on the context. During gameplay, you might have been retrieving a lot of entities and components from the pools, which made them grow. Getting that memory back once a level has been completed would be a good idea if you need it for other purposes.
