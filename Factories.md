Factories can be used to create objects at runtime whilst ensuring they get their dependencies injected.  
If you are creating an object that expects dependencies at runtime, you should always use a factory to create it.

### Auto Factories
By default Injact will automatically create a factory for any object when you inject `IFactory<T>` into a class.  
The type that the factory is creating **does not** need to be bound to the container.

Once the factory has been resolved, call the `Create()` method to return a new object with its dependencies injected.

```csharp
public class MyClass
{
    public MyClass(IFactory<MyOtherClass> factory)
    {
        var created = factory.Create();
    }
}
```

#### Passing Parameters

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

Only **one** of each type can be passed to create, for example you cannot pass two `int` values.  
Consider wrapping your configuration in a wrapper class as below if you require this.

```csharp
public class MyWrapperClass
{
    public int Value1 { get; }
    public int Value2 { get; }

    public MyWrapperClass(int value1, int value2)
    {
        Value1 = value1;
        Value2 = value2;
    }
}
```

```csharp
public class MyClass
{
    public MyClass(IFactory<MyOtherClass> factory)
    {
        var created = factory.Create(new MyWrapperClass(1, 20));
    }
}
```

### Custom Factories
If you need to create a factory that does something more complex than just creating an object, you can create a custom factory by inheriting from `Factory<T>` and overriding the `Create()` method, or implementing `IFactory<T>`.

You will need to manually bind your custom factory to the container before using it.