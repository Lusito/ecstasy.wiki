
### Engine

The [`Engine`](http://lusito.github.io/ECS-tasy/class_e_c_s_1_1_engine.html) class is the center of the framework. Typically, you would have only one instance per application.

```cpp
Engine engine;
```

The constructor also has parameters to specifiy pool sizes:
```cpp
Engine (int entityPoolInitialSize = 10, int entityPoolMaxSize = 100, int componentPoolInitialSize = 10, int componentPoolMaxSize = 100);
```
Each component class will have a dedicated pool with the specified configuration.

You will learn more about the operations you can do with `Engine` throughout this article.

### Entities

In ECS-tasy, [entities](http://lusito.github.io/ECS-tasy/class_e_c_s_1_1_entity.html) are simple bags of components grouped under a unique identifier. All non zero entity IDs are considered valid.
Instead of instantiating entity objects manually, we have to ask our`Engine` for a new instance.

```cpp
Entity *entity = engine.createEntity();
uint64_t id = entity->getId();
```

Entities need to be explicitly added to the engine so as to be processed by systems. Entities will have invalid IDs until they're added to an engine.

```cpp
engine.addEntity(entity);
```

Removing entities from the engine is rather simple.
Calling `engine.removeEntity()` puts the entity back into the pool ([possibly delayed](Special-considerations)). After returning an entity to the pool, its id will be set to `0`. Valid entities will always have a non zero id.

```cpp
engine.removeEntity(entity);
```

Entities can be retrieved from the engine using their ID.

```cpp
Entity *entity = engine.getEntity(id);
```

### Components

[Components](http://lusito.github.io/ECS-tasy/struct_e_c_s_1_1_component.html) are meant to be data bags and nothing more. All logic should be placed in entity systems. To define a new component, you only need to implement the `Component` interface.


In the following example we define two components: `PositionComponent` and `VelocityComponent`.

```cpp
struct PositionComponent : public Component<PositionComponent> {
	float x = 0.0f;
	float y = 0.0f;
	void reset() override {
		x = y = 0;
	}
};
struct VelocityComponent : public Component<VelocityComponent> {
	float x = 0.0f;
	float y = 0.0f;
	void reset() override {
		x = y = 0;
	}
};
```

It is important, that the template parameter is the topmost class. So if you do extend components (which you should avoid), make sure to make the base classes pass a template parameter as well.

The reset method will be called when the component gets removed and added back to the pool.

The collection of components an entity has will determine its behaviour. Adding components to an entity is dead easy. However, mind that Entities can only hold one component instance of each class. So, if you try to add two instances of the same class, the second one will replace the old one.

```cpp
entity->add(engine.createComponent<PositionComponent>());
entity->add(engine.createComponent<VelocityComponent>());
```

You can remove components from entities any time ([this might be delayed](Special-considerations)).
Components will automatically be returned to their pools once they are removed from their entity.

```cpp
entity->remove<PositionComponent>();
entity->removeAll();
```

Retrieving components can be done as follows.

```cpp
PositionComponent *position = entity->get<PositionComponent>();
VelocityComponent *velocity = entity->get<VelocityComponent>();
```

You can get them all at once by doing this.

```cpp
 const std::vector<ComponentBase *> &components = entity->getAll();
```

You can iterate over them either with a classic loop.

```cpp
for (std::vector<ComponentBase *>::size_type i = 0; i < components.size(); ++i) {
	ComponentBase *c = components.get(i);
	...
}
```

Or a *for each* approach.

```cpp
for (ComponentBase *c : components) {
	...
}
```

### Cleaning up pools

It is possible to remove(delete) all unused components and entities from their pools whenever you want to.

```cpp
engine.clearPools();
```

It might be the advisable way of doing things depending on the context. During gameplay, you might have been retrieving a lot of entities and components from the pools, which made them grow. Getting that memory back once a level has been completed would be a good idea if you need it for other purposes.
