Properties of `IList<>` and `IDictionary<,>` and there derivations are supported.
* Implementations must provide a default constructor
* `IList<>` will instantiated with `List<>`
* `IDictionary<,>` will instantiated with `Dictionary<>`
* Collection must be parameterized with copyable types.

## `IList<>`

### Your code
    [AddDeepCopyConstructor]
    public class ClassWithListObject
    {
        public IList<SomeObject> List { get; set; }
    }

### What get's compiled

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

## `IDictionary<,>`

### Your code
    [AddDeepCopyConstructor]
    public class ClassWithDictionary
    {
        public IDictionary<SomeKey, SomeObject> Dictionary{ get; set; }
    }

### What get's compiled

    public class ClassWithDictionary
    {
        public IDictionary<SomeKey, SomeObject> Dictionary { get; set; }

        public ClassWithDictionary() { }

        public ClassWithDictionary(ClassWithDictionary obj)
        { 
          if (obj.Dictionary != null)
          {
            this.Dictionary = (IDictionary<SomeKey, SomeObject>) new System.Collections.Generic.Dictionary<SomeKey, SomeObject>();
            foreach (KeyValuePair<SomeKey, SomeObject> keyValuePair in (IEnumerable<KeyValuePair<SomeKey, SomeObject>>) obj.Dictionary)
              this.Dictionary[new SomeKey(keyValuePair.Key] = keyValuePair.Value != null ? new SomeObject(keyValuePair.Value) : (SomeObject) null;
          }
    }

