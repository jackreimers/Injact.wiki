When binding classes or objects you can use chained methods to specify how the object should be bound to the container from within your [installer](installers).  

```csharp
public class MyInstaller : Installer
{
    public MyInstaller(DiContainer container) 
        : base(container) { }

    public override void InstallBindings()
    {
        Container
            .Bind<MyClass>
            .AsSingleton()
            .Finalise();
    }
}
```

> **Warning**  
> `Finalise` needs to be called on each binding.  

Below are all the available methods and their use cases.

### Bind\<TConcrete\>  
Bindings set via `Bind<TConcrete>` can only be resolved via `TConcrete`.
- `TConcrete` must be a non-abstract concrete class.

```csharp
public override void InstallBindings()
{
    Container.Bind<MyClass>();
}
```

### Bind\<TInterface, TConcrete\>
Bindings set via `Bind<TInterface, TConcrete>` can be resolved via `TInterface` or `TConcrete`.
- `TInterface` can be any interface that `TConcrete` implements.
- `TConcrete` must be a non-abstract concrete class.

```csharp
public override void InstallBindings()
{
    Container.Bind<IClass, MyClass>();
}
```

### BindFactory\<TFactory, TObject\>
Used to bind a factory to the container.
- `TFactory` must be a class that inherits from `Factory<TObject>` and **cannot** be an interface.
- `TObject` is the object the factory will create.

See [Factories](#-factories) for more information.

### WhenInjectedInto\<TValue>
Used to control what classes a binding can be resolved by. 
- If the binding is requested by a type not specified in `WhenInjectedInto` the injection will fail.
- Can be chained to add multiple classes.

```csharp
public override void InstallBindings()
{
    Container
        .Bind<IClass, MyClass>()
        .WhenInjectedInto<MyClass>()
        .WhenInjectedInto(typeof(MyOtherClass)); 
}
```

### FromInstance
Used to bind an already created object to the container.
- Instance bindings must be singletons and calling `FromInstance` will automatically set the binding as a singleton.

```csharp
public override void InstallBindings()
{
    Container
        .Bind<IClass, MyClass>()
        .FromInstance(new MyClass());
}
```

### FromNode
Similar to `FromInstance` but for Godot nodes.
- The script attached to the node must be assignable to the type being bound.
- Node bindings must be singletons and calling `FromNode` will automatically set the binding as a singleton.

```csharp
public class MyNodeInstaller : NodeInstaller
{
    [Export] private Node myNode;
    
    public override void InstallBindings()
    {
        Container
            .Bind<IClass>()
            .FromNode(myNode);
    }
}
```

### AsSingleton
Used to set the binding lifetime to singleton.
- All classes that request this type will get the same instance.

```csharp
public override void InstallBindings()
{
    Container
        .Bind<IClass, MyClass>()
        .AsSingleton();
}
```

### AsTransient
Sets the binding lifetime to transient.
- All classes that request this type will get a new instance.
- This is default and calling it is redundant, but can help with readability.

```csharp
public override void InstallBindings()
{
    Container
        .Bind<IClass, MyClass>()
        .AsTransient();
}
```

### Immediate
Used to set the bound object to be created immediately. 
- Used in conjunction with `AsSingleton`.
- When a binding is set to `Immediate` an instance of it will be created immediately and not when it is first requested.

```csharp
public override void InstallBindings()
{
    Container
        .Bind<IClass, MyClass>()
        .AsSingleton()
        .Immediate();
}
```

### Delayed
Used to set the bound object to be created only when it is first requested.
- Used in conjunction with `AsSingleton`. 
- When a binding is set to `Delayed` an instance of it will not be created until it is first requested.
- This is default and calling it is redundant, but can help with readability.

```csharp
public override void InstallBindings()
{
    Container
        .Bind<IClass, MyClass>()
        .AsSingleton()
        .Delayed();
}
```