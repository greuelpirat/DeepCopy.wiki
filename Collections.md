Properties of `IList<>` and `IDictionary<,>` and there derivations are supported.
* Implementations must provide a default constructor
* `IList<>` will instantiated with `List<>`
* `IDictionary<,>` will instantiated with `Dictionary<>`

## `IList<>`

### Your code
    [AddDeepCopyConstructor]
    public class ClassWithListObject
    {
        public IList<SomeObject> List { get; set; }
    }

### What get's compiled

    [AddDeepCopyConstructor]
    public class ClassWithList
    {
        public IList<SomeObject> List { get; set; }

        public ClassWithList() { }

        public ClassWithList(ClassWithList obj)
        { 
          if (obj.List != null)
          {
            this.List = (IList<SomeObject>) new System.Collections.Generic.List<SomeObject>();
            for (int index = 0; index < obj.List.Count; ++index)
              this.List.Add(obj.List[index] != null ? new SomeObject(obj.List[index]) : null);
          }
    }