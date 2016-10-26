### Entity Systems

[`EntitySystem`](http://lusito.github.io/ecstasy/class_e_c_s_1_1_entity_system.html) derived classes contain the logic that process our game entities. These are the methods you can override.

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
	void update(float deltaTime) override {
	}
    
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

`Engine` will update all the registered entity systems every frame according to their priority order. The lower the priority level, the sooner the system will be updated. Keep in mind that you cannot change the priority of the system once its been added to the engine. Do the following to register a system with the engine.

```cpp
engine.emplaceSystem<MovementSystem>(); // returns MovementSystem*
```

Arguments passed to emplaceSystem will be passed to the systems constructor.
Note that when adding two systems of the same class the second will replace the first.

Anytime you want, you can unregister a system from the engine (which will effectively delete it).

```cpp
engine.removeSystem<MovementSystem>();
```

A system can be retrieved from an engine reference by its class.

```cpp
auto movementSystem = engine.getSystem<MovementSystem>(); // returns MovementSystem*
```

You can enable/disable systems whenever you want. So, if what you need is to temporarily pause a system, you do not really need to keep registering and unregistering it. When a system is disabled, it will not be updated by the engine.

```cpp
movementSystem->setProcessing(false);
``` 

ecstasy comes with a few abstract [[built-in entitysystems|Built-in entitysystems]] that might make your life easier and avoid some boilerplate code.