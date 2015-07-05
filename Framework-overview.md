One of ECS-tasy's main advantages is its clean API, which makes it easy to use the right way and hard to break it. Let us take a look at how to use it, step by step. Bear in mind this is just a guide, for a complete API reference, please refer to the [doxygen documentation](#).

First, make sure you understand what an [[Entity Component System]] is.

Here is an UML class diagram that will help you understand ECS-tasy's architecture.

![](https://github.com/Lusito/ECS-tasy/blob/develop/architecture.png)

* **[Entity](#)**: simple containers of components.
* **[Component](#)**: interface for your game Components to implement, they are supposed to be bags of data with no logic whatsoever.
* **[Family](#)**: used to represent a set of entities with a specific collection of components.
* **[Engine](#)**: main class of the framework, manages all entities and systems.
* **[EntitySystem](#)**: allows you to implement game logic that may operate on entities of a given family.
* **[Signal](#)**: allows you send and connect to various signals.

### Pooling
In games where entities are constantly created and destroyed memory (de)allocation might become a problem. Imagine a space shooter where ships are firing projectiles at very high rates and explosions come and go rather fast. There is no need to allocate new memory every time.

Luckily enough, ECS-tasy has been designed with both ease of use and performance in mind. It features a very convenient [pooling system](http://en.wikipedia.org/wiki/Object_pool_pattern) which will solve this problem without too much hassle.
