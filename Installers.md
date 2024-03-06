There are two types of installers used to bind dependencies to the container.

`Installer` 
- Intended for binding native C# classes to the container.
- Does not interact with the Godot editor and can only be created in code.  

`NodeInstaller` 
- Intended for binding Godot nodes to the container, but can also be used for native C# classes.
- Interacts with the Godot editor and must exist as a node in the scene tree.

### ✨ Creating an Installer
1. Create a new class that inherits from `Installer` or `NodeInstaller`.
2. Override the `InstallBindings` method.

### ✨ Creating Bindings
Classes can be bound to containers using the following syntax.

```csharp
public class MyInstaller : Installer
{
    public override void InstallBindings()
    {
        // Bind a class to the container.
        Container.Bind<MyClass>();
    }
}
```

```csharp
public class MyNodeInstaller : NodeInstaller
{
    [Export] private Node myNode;
    
    public override void InstallBindings()
    {
        // Bind a class to the container.
        Container
            .Bind<NodeType>()
            .FromNode(myNode);
    }
}
```