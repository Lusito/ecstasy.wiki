[`EntitySystem`](http://lusito.github.io/ecstasy/class_e_c_s_1_1_entity_system.html) derived classes contain the logic that process our game entities.

### Creating a custom EntitySystem
In addition to extending the [[built-in entitysystems|Built-in entitysystems]], you can extend [`EntitySystem`](http://lusito.github.io/ecstasy/class_e_c_s_1_1_entity_system.html) itself.

These are the methods you can override.

```cpp
/**
* Called when this EntitySystem is added to an {@link Engine}.
* @param engine The {@link Engine} this system was added to.
*/
virtual void addedToEngine(Engine* engine);

/**
* Called when this EntitySystem is removed from an {@link Engine}.
* @param engine The {@link Engine} the system was removed from.
*/
virtual void removedFromEngine(Engine* engine);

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
	const std::vector<Entity*>* entities = nullptr;
public:
	explicit MovementSystem(int priority = 0) : EntitySystem<T>(priority) {}

	void addedToEngine(Engine* engine) override {
		entities = engine->getEntitiesFor(Family::all<PositionComponent, VelocityComponent>().get());
	}
    
	void update(float deltaTime) override {
		for (auto entity: entities) {
			auto position = entity->get<PositionComponent>();
			auto velocity = entity->get<VelocityComponent>();
			
			position->x += velocity->x * deltaTime;
			position->y += velocity->y * deltaTime;
		}
	}
};

```
Of course, the above can be simplified, by using the built-in [[IteratingSystem|Built-in-EntitySystems#iteratingsystem]]

### Adding EntitySystems to the Engine.
An Engine can never hold two systems of the same class. So when adding a system of the same class twice, the second will replace the first.

Do the following to register a system with the engine.

```cpp
engine.emplaceSystem<MovementSystem>(); // returns MovementSystem*
```

Arguments passed to emplaceSystem will be passed to the systems constructor.

You can also use `engine.addSystem()` if you want to create and destroy the system yourself.

### Removing an EntitySystem from the Engine
Anytime you want, you can unregister a system from the engine (which will effectively delete it, if have no shared_ptr to it).

```cpp
engine.removeSystem<MovementSystem>();
```

### Updating all systems

A call to `engine.update(deltaTime);` will update all the registered entity systems according to their priority order. The lower the priority level, the sooner the system will be updated. Keep in mind that the systems will only be sorted on insertion, so if you change the priority of a system, make sure to call `engine.sortSystems()`.

### Retrieving an EntitySystem from the Engine.
A system can be retrieved from an engine reference by its class.

```cpp
auto movementSystem = engine.getSystem<MovementSystem>(); // returns MovementSystem*
```

### Enabling/disabling EntitySystems without removing them.
You can enable/disable systems whenever you want. So, if what you need is to temporarily pause a system, you do not need to remove and later re-add it. When a system is disabled, it will not be updated by the engine.

```cpp
movementSystem->setProcessing(false);
``` 

### Built-in EntitySystems
ecstasy comes with a few abstract [[built-in entitysystems|Built-in entitysystems]] that might make your life easier and avoid some boilerplate code.