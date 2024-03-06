Injact supports constructor, field, property and method injection via the `[Inject]` and `[InjectOptional]` attributes.  
There are different use cases for each type, but ultimately it is up to you which you use.

#### Attributes
- If the requested type is not found when using `[Inject]` an exception will be thrown.
- If the requested type is not found when using `[InjectOptional]` the injected value will be null and no exception will be thrown.

#### Key Points
- Injection occurs on `_EnterTree()`. 
- You should not attempt to access injected values until or after `_Ready()`.
- Fields, properties and methods **do not** need to be public to be injected into.
- Properties **do not** need a setter to be injected into.
- Fields **can** be injected into if they are readonly. 

#### Limitations️
- Constructor injection **is not** supported for Godot nodes.
- Injection will not occur if an object is created using `new` instead of being created by the container - see [Factories](#-factories) for more information.

#### Constructor Injection
> **Warning**  
> Constructor injection **is not** supported for Godot nodes.

When using constructor injection you do not need to add a `[Inject]` attribute to the constructor, unless you have multiple constructors.  
By default, Injact will use the constructor with the most parameters.

```csharp
public class MyClass
{
    private readonly IClass _class;
    
    public MyClass(IClass class)
    {
        _class = class;
    }
}
```

In the above example, provided the required binding is set up, `MyClass` will be injected with an instance of `IClass` when it is created.

#### Field Injection
Decorate a field with `[Inject]` or `[InjectOptional]` to have it injected into.

```csharp
public class MyClass : Node
{
    [Inject] private readonly IClass _class;
}
```

#### Property Injection
> **Note**  
> Properties can be injected into regardless of whether or not they have a setter.  

Decorate a property with `[Inject]` or `[InjectOptional]` to have it injected into.

```csharp
public class MyClass : Node
{
    //Both of these properties will be injected into
    [Inject] public IClass Property1 { get; }
    [Inject] public IOtherClass Property2 { get; set; }
}
```

#### Method Injection
Decorate a method of any type or name with `[Inject]` or `[InjectOptional]` to have it injected into.

```csharp
public class MyClass : Node
{
    private IClass _class;
    
    [Inject] 
    public void Inject(IClass injected) 
    {
        _class = injected;
    }
}
```
