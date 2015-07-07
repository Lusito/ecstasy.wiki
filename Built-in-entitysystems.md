ECS-tasy comes with a few Entity Systems that will spare you from typing boilerplate code.

1. [IteratingSystem](#iteratingsystem) 
  * Iterate over a Family of entities
2. [IntervalSystem](#intervalsystem)
  * Run code at a constant interval
3. [IntervalIteratingSystem](#intervaliteratingsystem)
  * Iterate over a Family of entities at a constant interval
4. [SortedIteratingSystem](#sortediteratingsystem)
  * Iterate over a sorted Family of entities

### IteratingSystem

Most of the time, you will only need to iterate over a family of entities. In that case you can just extend the [`IteratingSystem`](http://lusito.github.io/ECS-tasy/class_e_c_s_1_1_iterating_system.html) class and override its `processEntity()` method.

```cpp
class MovementSystem : public IteratingSystem<MovementSystem> {
public:
	MovementSystem ()
		:IteratingSystem(Family::all<PositionComponent, VelocityComponent>().get()) {}
	void processEntity (Entity *entity, float deltaTime) override {
		PositionComponent *position = entity->get<PositionComponent>();
		VelocityComponent *velocity = entity->get<SpyComponent>();
			
		position->x += velocity->x * deltaTime;
		position->y += velocity->y * deltaTime;
	}
};
```

### IntervalSystem

Sometimes you might want to make a system not run every tick, but at constant intervals. Rather than messing about with `setProcessing()` you can extend the [`IntervalSystem`](http://lusito.github.io/ECS-tasy/class_e_c_s_1_1_interval_system.html) class and implement its `updateInterval()` method.

```cpp
class MovementSystem : public IntervalSystem<MovementSystem> {
public:
	MovementSystem(float interval) : IntervalSystem(interval) {}
	
protected:
	void updateInterval () override {
		for (auto entity : *entities) {
			PositionComponent *position = entity->get<PositionComponent>();
			VelocityComponent *velocity = entity->get<SpyComponent>();
				
			position->x += velocity->x * interval;
			position->y += velocity->y * interval;
        }
	}
	
public:
	void addedToEngine(Engine *engine) override {
		entities = engine->getEntitiesFor(family);
	}
};

```

### IntervalIteratingSystem

It is also possible to have the best of both worlds (`IteratingSystem` and `IntervalSystem`) thanks to [`IntervalIteratingSystem`](http://lusito.github.io/ECS-tasy/class_e_c_s_1_1_interval_iterating_system.html). In this case, you will need to implement its `processEntity(Entity)` method.

### SortedIteratingSystem

Whenever you need to iterate over a family of entities in a specific order, [`SortedIteratingSystem`](http://lusito.github.io/ECS-tasy/class_e_c_s_1_1_sorted_iterating_system.html) will be your friend. You simply need to specify the family a comparator and implement the `processEntity()` method.

Let's say we're writing a `RenderingSystem` that processes entities with a `RenderableComponent` and a `PositionComponent`. The `z` value of the position will determine the order in which entities are processed, the system will sort them for you automatically.


```cpp
struct Less {
	bool operator () (Entity *a, Entity *b) {
		auto ac = a->get<PositionComponent>();
		auto bc = b->get<PositionComponent>();
		return ac->z < bc->z;
	}
};

class RenderingSystem : public SortedIteratingSystem<RenderingSystem, Less> {
public:
	std::deque<std::string> expectedNames;
	RenderingSystem() : SortedIteratingSystem(Family::all<RenderableComponent, PositionComponent>().get(), Less()) {}

	void processEntity(Entity *entity, float deltaTime) override {
		// Render the entity
	}
}
```