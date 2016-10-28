One of ecstasy's main advantages is its clean API, which makes it easy to use the right way and hard to break it. Let us take a look at how to use it, step by step. Bear in mind this is just a guide, for a complete API reference, please refer to the [doxygen documentation](http://lusito.github.io/ecstasy/annotated.html).

First, make sure you understand what an [Entity Component System](http://www.gamedev.net/page/resources/_/technical/game-programming/understanding-component-entity-systems-r3013) is.

Here is an UML class diagram that will help you understand ecstasy's architecture.

![](https://github.com/Lusito/ecstasy/blob/develop/architecture.png)

* **[Entity](http://lusito.github.io/ecstasy/class_e_c_s_1_1_entity.html)**: simple containers of components.
* **[Component](http://lusito.github.io/ecstasy/struct_e_c_s_1_1_component.html)**: interface for your game Components to implement, they are supposed to be bags of data with no logic whatsoever.
* **[Family](http://lusito.github.io/ecstasy/class_e_c_s_1_1_family.html)**: used to represent a set of entities with a specific collection of components.
* **[Engine](http://lusito.github.io/ecstasy/class_e_c_s_1_1_engine.html)**: main class of the framework, manages all entities and systems.
* **[EntitySystem](http://lusito.github.io/ecstasy/class_e_c_s_1_1_entity_system.html)**: allows you to implement game logic that may operate on entities of a given family.
* **[Signal](http://lusito.github.io/ecstasy/struct_signal11_1_1_signal.html)**: allows you send and connect to various signals.

### MemoryManager
In games where entities are constantly created and destroyed memory (de)allocation might become a problem. Imagine a space shooter where ships are firing projectiles at very high rates and explosions come and go rather fast. There is no need to allocate new memory every time.

Luckily enough, ecstasy has been designed with both ease of use and performance in mind. It features a very convenient memory manager, which will solve this problem without too much hassle. You can also replace the default memory manager with your own.