## Features
- Creates copy instructions for properties with backing fields.
- Mark a class with `AddDeepCopyConstructor`-Attribute to create a deep copy constructor.
- Mark a static method with `DeepCopyExtension`-Attribute to create a nullable deep copy method that supports [inheritance](Inheritance).
- Mark an existing copy constructor with `InjectDeepCopy` to insert deep copy instructions before your code. [Details](Constructors)
- Mark a property with `IgnoreDuringDeepCopy` to skip this property.
- Mark a property with `DeepCopyByReference` to copy by reference.
- Collections of types `IList<>`, `ISet<>` and `IDictionary<,>` are supported and described [here](Collections)

## Start with `DeepCopyExtension`

To create a compileable method you can call simply return the parameter:
```csharp
[DeepCopyExtension]
public static MyType DeepCopy(this MyType myType) => myType;
```
or throw an exception
```csharp
[DeepCopyExtension]
public static MyType DeepCopy(this MyType myType) => throw new NotImplementedException();
```
### What gets compiled
The method body will be fully replaced.
```csharp
public static MyType DeepCopy(this MyType myType) {
    return myType != null ? new MyType(myType) : null;
}
```
and `MyType` will automatically receive a [deep copy constructor](Constructors).

## Not supported
* Fields
* Properties without backing field
* Properties of types missing copy constructor
* Properties of type `System.Object`
* Collection parameterized with types missing copy constructors
* Collection parameterized with `System.Object` like `IList<object>`