Factories can be used to create objects at runtime whilst ensuring they get their dependencies injected.  
If you are creating an object that expects dependencies at runtime, you should always use a factory to create it.

#### Auto Factories
By default Injact will automatically create a factory for any object when you inject `IFactory<T>` into a class.  
The type that the factory is creating **does not** need to be bound to the container.

```csharp
public class MyClass
{
    public MyClass(IFactory<MyOtherClass> factory)
    {
        var created = factory.Create();
    }
}
```

##### Passing Parameters

You can pass parameters to the create method and Injact will attempt to map them to the created type if there is a suitable constructor.  

```csharp
public class MyClass
{
    public MyClass(IFactory<MyOtherClass> factory)
    {
        var created = factory.Create("Object Name", 10);
    }
}
```

Only **one** of each type can be passed to create. For example you cannot pass two int values.  
Consider wrapping your configuration in a wrapper class if you require this.

```csharp
public class MyWrapperClass
{

    public MyWrapperClass(int value1, int value2)
    {
        var created = factory.Create("Object Name", 10);
    }
}
```

```csharp
public class MyClass
{
    public MyClass(IFactory<MyOtherClass> factory)
    {
        var created = factory.Create("Object Name", 10);
    }
}
```