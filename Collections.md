Properties of `IList<>` and `IDictionary<,>` and there derivations are supported.
* Implementations must provide a default constructor
* `IList<>` will instantiated with `List<>`
* `ISet<>` will instantiated with `HashSet<>`
* `IDictionary<,>` will instantiated with `Dictionary<>`
* Collection must be parameterized with copyable types.
* Collection must provide a default constructor.

## `IList<>`

### Your property
```csharp
public class SomeClass {
    public IList<SomeObject> List { get; set; }
}
```

### What get's compiled
```csharp
if (obj.List != null)
{
    this.List = (IList<SomeObject>) new System.Collections.Generic.List<SomeObject>();
    for (int index = 0; index < obj.List.Count; ++index)
        this.List.Add(obj.List[index] != null ? new SomeObject(obj.List[index]) : null);
}
```

## `ISet<>`

### Your property
```csharp
public class SomeClass {
    public ISet<SomeObject> Set { get; set; }
}
```

### What get's compiled
```csharp
if (obj.Set != null)
{
    this.Set = (ISet<SomeObject>) new System.Collections.Generic.HashSet<SomeObject>();
    foreach (SomeObject o in (IEnumerable<SomeObject>) obj.Dictionary)
        this.Set.Add(o != null ? new SomeObject(o) : (SomeObject) null);
}
```

## `IDictionary<,>`

### Your property
```csharp
public class SomeClass {
    public IDictionary<SomeKey, SomeObject> Dictionary { get; set; }
}
```

### What get's compiled
```csharp
if (obj.Dictionary != null)
{
    this.Dictionary = (IDictionary<SomeKey, SomeObject>) new System.Collections.Generic.Dictionary<SomeKey, SomeObject>();
    foreach (KeyValuePair<SomeKey, SomeObject> keyValuePair in (IEnumerable<KeyValuePair<SomeKey, SomeObject>>) obj.Dictionary)
        this.Dictionary[new SomeKey(keyValuePair.Key] = keyValuePair.Value != null ? new SomeObject(keyValuePair.Value) : (SomeObject) null;
}
```