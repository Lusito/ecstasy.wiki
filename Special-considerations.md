Here are a couple of details on how ecstasy deals with special situations you might want to know about.

### Delayed removal of entities and components

* Entity addition and removal requests will be delayed if issued while an entity system is being updated. This is because removing it immediately would affect family iteration. Outstanding removal operations will be carried out as soon as the current entity system finishes updating.
* Component additions and removals will also be delayed when in the middle of an entity system update call. This is for the same reasons as entity removals.

As said, Entities with non-zero id are valid (i.e. added to the engine). There is a method to check this:

```cpp
if (entity->isValid()) {
	// Entity is valid
}
```

But: As stated above, entities might not be removed instantly, so isValid() might still return true after calling `engine.removeEntity(entity);`. You can check if an entity is scheduled for removal with `entity->isScheduledForRemoval()`.

### Reducing memory footprint

After you've done a lot of allocations and deallocations with the engine, there might be some unused memory cached. If you want to reduce this, you can do so:.

```cpp
engine.reduceMemory();
```

It might be the advisable way of doing things depending on the context. During gameplay, you might have been retrieving a lot of entities, which created memory blocks no longer in use. Getting that memory back once a level has been completed would be a good idea if you need it for other purposes.

### Custom MemoryManager

**Note:** This is only for the advanced users who are not satisfied with the built-in memory manager.

`Engine` also has a constructor which supports a custom memory manager:
```cpp
Engine (std::shared_ptr<MemoryManager> memoryManager);
```

All you need to do is implement the methods in MemoryManager and pass a shared_ptr to the constructor.