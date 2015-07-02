ECS-tasy offers a very simple and easy to understand API. Here is an UML class diagram that will help you understand ECS-tasy's architecture.

(Note: This is from Ashley and does not reflect the ECS-tasy API yet)
![](http://i.imgur.com/rkUM4VD.png)


* **[Entity](#)**: simple containers of components.
* **[Component](#)**: interface for your game Components to implement, they are supposed to be bags of data with no logic whatsoever.
* **[Family](#)**: used to represent a set of entities with a specific collection of components.
* **[Engine](#)**: main class of the framework, manages all entities and systems.
* **[EntitySystem](#)**: allows you to implement game logic that may operate on entities of a given family.