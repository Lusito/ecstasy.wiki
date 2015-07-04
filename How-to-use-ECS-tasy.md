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
### Pooling
In games where entities are constantly created and destroyed memory (de)allocation might become a problem. Imagine a space shooter where ships are firing projectiles at very high rates and explosions come and go rather fast. There is no need to allocate new memory every time.

Luckily enough, ECS-tasy has been designed with both ease of use and performance in mind. It features a very convenient [pooling system](http://en.wikipedia.org/wiki/Object_pool_pattern) which will solve this problem without too much hassle.


### Entity signals

todo

### Special considerations

Here are a couple of details on how ECS-tasy deals with special situations you might want to know about.

* Entity removal requests will be delayed if issued while an entity system is being updated. This is because removing it immediately would affect family iteration. Outstanding removal operations will be carried out as soon as the next entity system finishes updating.
* Component additions and removals will also be delayed when in the middle of an entity system update call. This is for the same reasons as entity removals.

As said, Entities with non-zero id are valid (i.e. added to the engine). There is a method to check this:

```cpp
if (entity->isValid()) {
	// Entity is valid
}
```

But: As stated above, entities might not be removed instantly, so isValid() might still return true after calling `engine.removeEntity(entity);`. You can check if an entity is scheduled for removal with `entity->isScheduledForRemoval()`.

### Updating the engine

Everything is in place to start ticking the engine. You should be calling `engine.update()` once per frame with the elapsed time since the last frame. This will trigger an update on all the systems according to their priority order and thus, our game logic will work its magic.

```cpp
engine.update(deltaTime);
```