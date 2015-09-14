# Reflection Extensions
## Assembly
### Assembly.AssemblyDirectory()
Returns the directory for the Assembly

## Attributes
### Assembly.GetAllTypesWithAttribute<AttributeType>()
As the method name states, it returns an IEnumerable containing all types from the Assembly that have the <AttributeType>

### Type.InspectProperties<AttributeType>()
Gets all properties from the type that are marked with the specified attribute. This returns a list of 
AttributeMemberPair, a class containing the PropertyInfo and its Attribute

### Type.InspectMethods<AttributeType>()
Gets all methods from the type that are marked with the specified attribute. This returns a list of 
AttributeMemberPair, a class containing the MethodInfo and its Attribute

### Type.GetAnnotatedProperty<AttributeType>()
Returns the first Property that has the specified Attribute

### Type.GetMethodAttribute<AttributeType>(string method)
Returns the specified attribute associated to the method.

### Type.GetAttribute<AttributeType>()
Gets the attribute for the type at class level

## Properties
### Expression.GetProperty()
WIP

## Types
### Type.GetNameWithoutGenericArity()
WIP
### Type.IsSubtypeOf<SuperType>()
Returns true if the Type is subtype of <SuperType>


```c#
var list = new List<string> { "A", "B", "C", "D" };
Console.WriteLine(list.JoinWithComma());
// output:
// A, B, C, D
```
