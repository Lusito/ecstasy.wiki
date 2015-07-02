1. [Engine](#engine)
2. [Entities](#entities)
3. [Components](#components)
5. [Entity families](#entity-families)
6. [Entity Systems](#entity-systems)
7. [Entity Signals](#entity-signals)
8. [Updating the engine](#updating-the-engine)
9. [Special considerations](#special-considerations)

One of ECS-tasy's main advantages is its clean API, which makes it easy to use the right way and hard to break it. Let us take a look at how to use it, step by step. Bear in mind this is just a guide, for a complete API reference, please refer to the [doxygen documentation](#).

First, make sure you understand what an [[Entity System|About Entity Systems]] is.

### Engine

The [`Engine`](#) class is the center of the framework. Typically, you would have only one instance per application.

```cpp
Engine engine;
```

You will learn more about the operations you can do with `Engine` throughout this article.

### Entities

In ECS-tasy, [entities](#) are simple bags of components grouped under a unique identifier. All non zero entity IDs are considered valid.

```cpp
Entity *entity = new Entity();
uint64_t id = entity->getId();
```

Entities need to be explicitly added to the engine so as to be processed by systems. Entities will have invalid IDs until they're added to an engine.

```cpp
engine.addEntity(entity);
```

Removing entities from the engine is rather simple.

```cpp
engine.removeEntity(entity);
```

Entities can be retrieved from the engine using their ID.

```cpp
Entity *entity = engine.getEntity(id);
```

### Components

[Components](#) are meant to be data bags and nothing more. All logic should be placed in entity systems. To define a new component, you only need to implement the `Component` interface.

In the following example we define two components: `PositionComponent` and `VelocityComponent`.

```cpp

struct PositionComponent : public Component<PositionComponent> {
	float x = 0.0f;
	float y = 0.0f;
};
struct VelocityComponent : public Component<VelocityComponent> {
	float x = 0.0f;
	float y = 0.0f;
};
```

The collection of components an entity has will determine its behaviour. Adding components to an entity is dead easy. However, mind that Entities can only hold one component instance of each class. So, if you try to add two instances of the same class, the second one will replace the old one (warning: the old instance will currently leak).

```cpp
entity->add(new PositionComponent());
entity->add(new VelocityComponent());
```

You can remove components from entities any time(warning: the instance will currently leak).

```cpp
entity->remove<PositionComponent>();
entity->removeAll();
```

Retrieving components can be done as follows.

```cpp
PositionComponent *position = entity->get<PositionComponent>();
VelocityComponent *velocity = entity->get<VelocityComponent>();
```

You can get them all at once by doing this (todo: rename to getAll).

```cpp
 const std::vector<ComponentBase *> &components = entity->getComponents();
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

### Entity families

Entities with the same set of components can be grouped in [`Family`](#) objects. You can obtain a `Family` by specifying the list of component classes the entities belonging to said family must possess. This should satisfy most of your entity classification needs.

```cpp
Family family = Family::all<PositionComponent, VelocityComponent>().get();
```

A higher level of granularity can be achieved when it comes to grouping entities in families. You can specify:

* A set of components the entity must have.
* A set of components of which the entity must have at least one.
* A set of components the entity cannot have.

Imagine we want to group all entities that should be rendered. It certainly must have a position and either a texture or a particle system. Additionally, we need to make sure it is not invisible. These constraints can easily be represented the following way.

```cpp
Family family = Family::all<PositionComponent>()
					  .one<TextureComponent, ParticleComponent>()
					  .exclude<InvisibleComponent>()
					  .get();
```

The `Engine` has the capability of providing the full collection of entities that match a specific family.

```cpp
const std::vector<Entity *> *entities = engine.getEntitiesFor(family);
```

Iterating over them works the same way as with components.

### Entity Systems

[`EntitySystem`](#) derived classes contain the logic that process our game entities. These are the methods you can override.

```cpp
/**
* Called when this EntitySystem is added to an {@link Engine}.
* @param engine The {@link Engine} this system was added to.
*/
virtual void addedToEngine(Engine *engine);

/**
* Called when this EntitySystem is removed from an {@link Engine}.
* @param engine The {@link Engine} the system was removed from.
*/
virtual void removedFromEngine(Engine *engine);

/**
* The update method called every tick.
* @param deltaTime The time passed since last frame in seconds.
*/
virtual void update(float deltaTime);

/** @return Whether or not the system should be processed. */
virtual bool checkProcessing() const;

/** Sets whether or not the system should be processed by the {@link Engine}. */
virtual void setProcessing(bool processing);
```

For instance, let us say we want to change our entities' position according to their velocity. We can create a `MovementSystem` that takes care of it.

```cpp

class MovementSystem: public EntitySystem<MovementSystem> {
private:
	const std::vector<Entity *> *entities = nullptr;
public:
	/**
	* @param interval time in seconds between calls to {@link IntervalSystem#updateInterval()}.
	* @param priority
	*/
	explicit IntervalSystem(float interval, int priority = 0) : EntitySystem<T>(priority), interval(interval) {}
	void update(float deltaTime) override {
    }
    
	void addedToEngine(Engine *engine) override {
		entities = engine->getEntitiesFor(Family::all<PositionComponent, VelocityComponent>().get());
	}
    
	void update(float deltaTime) override {
		for (auto *entity: entities) {
			PositionComponent *position = entity->get<PositionComponent>();
			VelocityComponent *velocity = entity->get<VelocityComponent>();
			
			position->x += velocity->x * deltaTime;
			position->y += velocity->y * deltaTime;
		}
	}
};

```

`Engine` will update all the registered entity systems every frame according to their priority order. The lower the priority level, the sooner the system will be updated. Keep in mind that you cannot change the priority of the system once its been added to the engine. Do the following to register a system with the engine.

```cpp
MovementSystem *movementSystem = new MovementSystem();
engine.addSystem(movementSystem);
```

Anytime you want, you can unregister a system from the engine.

```cpp
engine.removeSystem(movementSystem);
```

A system can be retrieved from an engine reference by its class.

```cpp
MovementSystem *movementSystem = engine.getSystem<MovementSystem>();
```

You can enable/disable systems whenever you want. So, if what you need is to temporarily pause a system, you do not really need to keep registering and unregistering it. When a system is disabled, it will not be updated by the engine.

```cpp
movementSystem->setProcessing(false);
``` 

ECS-tasy comes with a few [[Built-in Entity Systems|built-in entity systems]] that might make your life easier and avoid some boilerplate code.

### Entity signals

todo

### Updating the engine

Everything is in place to start ticking the engine. You should be calling `engine.update()` once per frame with the elapsed time since the last frame. This will trigger an update on all the systems according to their priority order and thus, our game logic will work its magic.

```cpp
engine.update(deltaTime);
```

### Special considerations

Here are a couple of details on how ECS-tasy deals with special situations you might want to know about.

* Entity removal requests will be delayed if issued while an entity system is being updated. This is because removing it immediately would affect family iteration. Outstanding removal operations will be carried out as soon as the next entity system finishes updating.
* Component additions and removals will also be delayed when in the middle of an entity system update call. This is for the same reasons as entity removals.