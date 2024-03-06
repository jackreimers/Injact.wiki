Factories can be used to create objects at runtime whilst ensuring they get their dependencies injected.  
If you are creating an object that expects dependencies at runtime, you should always use a factory to create it.

#### Creating a Factory
You can create a factory similarly to creating an installer.

1. Create a class that inherits from `Factory<TValue>`.
2. Provide the type of object the factory will create as a generic type parameter.

```csharp
public class MyClass 
{
    //Code removed for brevity...
    
    Factory : Factory<MyClass> { }
}
```
> **Note**  
> In this example the factory is created as an inner class of `MyClass`, but it can be created anywhere.  

3. Bind the factory to the container.

```csharp
public override void InstallBindings()
{
    Container.BindFactory<MyClass.Factory>();
}
```

#### Using Factories
Once a factory is bound to the container, you can inject it into any class and use it to create objects.  
Factories can be resolved using their concrete type or their interface, i.e. `MyClass.Factory` or `IFactory<MyClass>`.

##### Creating Objects
Once the factory has been resolved, call the `Create()` method to return a new object with its dependencies injected.

```csharp
public class MyClass : Node
{
    [Inject] private readonly IFactory<MyClass> _factory;
    
    public MyClass CreateMyClass()
    {
        return _factory.Create();
    }
}
```

##### Creating Objects with Parameters
Passing parameters to factories during creation is not currently supported but is a planned feature.

#### Custom Factories
If you need to create a factory that does something more complex than just creating an object, you can create a custom factory by inheriting from `Factory<T>` and overriding the `Create()` method, or implementing `IFactory<T>`.