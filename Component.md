[Components](http://lusito.github.io/ecstasy/struct_e_c_s_1_1_component.html) are meant to be data bags and nothing more. All logic should be placed in ([EntitySystems](EntitySystem)). So it is recommended to declare components like plain c-structs. Adding getters and setters is acceptable though.

### Creating component classes
To define a new component, you only need to extend the `Component` class.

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

**Note:** It is important, that for `Component<T>`, T must be the topmost class. So if you do extend your own component class (which you should avoid), make sure to make the base classes have (and pass) a template parameter as well.

The collection of components an entity has will determine its behavior. Adding components to an entity is dead easy. However, mind that entities can not hold two components of the same class. So, when you add a component type twice, the second one will replace the first one.

### Adding components to an entity
You can assign components easily using emplace:
```cpp
entity->emplace<PositionComponent(); // returns PositionComponent*
entity->emplace<VelocityComponent>(); // returns VelocityComponent*
```

Note: emplace forwards any arguments to the constructor of your component class.

### Removing components from an entity

You can remove components from entities any time ([this might be delayed](Special-considerations)).
Components will automatically be deleted once they are actually removed from their entity.

```cpp
entity->remove<PositionComponent>(); // remove just one specific component
entity->removeAll(); // remove all components
```

### Getting an entities component
Retrieving components can be done as follows.

```cpp
auto position = entity->get<PositionComponent>(); // returns PositionComponent*
auto velocity = entity->get<VelocityComponent>(); // returns VelocityComponent*
```

`entity->get<T>()` will return `nullptr` if the component does not exist in the entity. You can use `entity->has<T>()` to check if the entity has a component of the specified class.

### Getting all components
You can get all components at once by doing this.

```cpp
 auto &components = entity->getAll(); // returns const std::vector<ComponentBase*>&
```

You can iterate over them either with a *for each* loop:
```cpp
for (auto component  : components) { // component  is of type ComponentBase*
	...
}
```

But also using a classic loop:
```cpp
for (std::vector<ComponentBase*>::size_type i = 0; i < components.size(); ++i) {
	auto component = components.get(i); // returns ComponentBase*
	...
}
```

