# Reflection Extensions
## Assembly

### Assembly.AssemblyDirectory()

## Attributes
### Assembly.GetAllTypesWithAttribute<AttributeType>()
### Type.InspectProperties<AttributeType>()
### Type.InspectMethods<AttributeType>()
### Type.GetAnnotatedProperty<AttributeType>()
### Type.GetMethodAttribute<AttributeType>(method)
### Type.GetAttribute<AttributeType>()

## Properties
### Expression.GetProperty()

## Types
### Type.GetNameWithoutGenericArity()
### Type.IsSubtypeOf<SuperType>()


```c#
var list = new List<string> { "A", "B", "C", "D" };
Console.WriteLine(list.JoinWithComma());
// output:
// A, B, C, D
```
