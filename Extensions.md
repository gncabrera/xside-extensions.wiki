# Extensions

## String Extensions

### Most used Joins
It's just a time saver. For example, if you need to show the keys and values of a Dictionary<string, string> separated by comma you should do something like:

```c#
string joined = string.Join(", ", dictionary.Select(pair => pair.Key + ": " + pair.Value));
```

But if you use XSide.System.Extensions namespace, it is simplified to

```c#
string joined = dictionary.JoinWithComma();
```

This is a set of the joins I use more, for example, to show the failing values in an Exception
```c#
throw new Exception("The following values are invalid: " + invalidList.JoinWithComma());
```

#### IEnumerable<string>.JoinWithComma()
```c#
var list = new List<string> { "A", "B", "C", "D" };
Console.WriteLine(list.JoinWithComma());
// output:
// A, B, C, D
```

#### IEnumerable<string>.JoinWithNewLine()
```c#
var list = new List<string> { "A", "B", "C", "D" };
Console.WriteLine(list.JoinWithNewLine());
// output:
// A
// B
// C
// D
```

#### Non-string Enumerables
```c#
For a non-string IEnumerable, the only thing to do is make a Linq Select and return the format we want.
var numbers = new List<int> { 1, 2, 3, 4, 5 };
Console.WriteLine(numbers.Select(n => n.ToString()).JoinWithComma());
// output:
// 1, 2, 3, 4, 5
```


#### Dictionary<string, string>.JoinWithComma()

```c#
var dictionary = new Dictionary<string, string>
            {
                {"keyA", "valA"},
                {"keyB", "valB"},
                {"keyC", "valC"}
            };

Console.WriteLine(dictionary.JoinWithComma());

// output:
// keyA: valA, keyB: valB, keyC: valC
```

#### Dictionary<string, string>.JoinWithNewLine()

```c#
var dictionary = new Dictionary<string, string>
{
    {"keyA", "valA"},
    {"keyB", "valB"},
    {"keyC", "valC"}
};

Console.WriteLine(dictionary.JoinWithNewLine());
// output:
// keyA: valA
// keyB: valB
// keyC: valC
```

#### Non-string dictionaries
For a non-string Dictionary, the only thing to do is make a Linq Select and return the format we want.
```c#
var dictionaryWithObjects = new Dictionary<string, MyObject> {
	{"Object1" , new MyObject{Description = "Desc1"}},
	{"Object2" , new MyObject{Description = "Desc2"}},
	{"Object3" , new MyObject{Description = "Desc3"}}
};
Console.WriteLine(dictionaryWithObjects.Select(pair => pair.Key + " - " + pair.Value.Description).JoinWithNewLine());

// output: 
// Object1 - Desc1
// Object2 - Desc2
// Object3 - Desc3
```
### String.Inject(params)
A simple way to call a string.Format(str, args).

## Conversion & Encodiing Extensions
### string.ConvertTo<T>();
Tries to convert the string to the specified Type. If the default value is set, this will be returned in case of any error.

```c#
Assert.AreEqual(1234, "1234".ConvertTo<int>());
Assert.AreEqual(12.34, "12.34".ConvertTo<decimal>());
Assert.IsTrue("true".ConvertTo<bool>());
Assert.IsTrue("TruE".ConvertTo<bool>());

"abcd".ConvertTo<int>(); // this line will throw an Exception
Assert.AreEqual(444, "abcd".ConvertTo<int>(444)); // this line will pass
```
### string.ConvertTo(type)
When using reflection, for example, we don't have access to generic parameters, so when we need to convert strings to some objects, we can use this tool. Tries to convert the string to the specified Type. If the default value is set, this will be returned in case of any error.

```c#
Assert.AreEqual(1234, "1234".ConvertTo(typeof(int)));
Assert.AreEqual(12.34, "12.34".ConvertTo(typeof(decimal)));
Assert.AreEqual(true, "true".ConvertTo(typeof(bool)));
Assert.AreEqual(true, "TruE".ConvertTo(typeof(bool)));

"abcd".ConvertTo(typeof(int)); // this line will throw an Exception
Assert.AreEqual(444, "abcd".ConvertTo(typeof(int), 444)); // this line will pass
```

### string.Base64Encoded() & string.Base64Decoded()
As the method names state, this two functions encode/decode string to/form Base64.

```c#
var value = "My plain string";
Console.WriteLine(value); // outputs: My plain string
var encoded = value.Base64Encoded();
Console.WriteLine(encoded); // outputs: TXkgcGxhaW4gc3RyaW5n
var decoded = encoded.Base64Decoded();
Console.WriteLine(decoded); // outputs: My plain string
```

## Enum Extensions
### Enum.GetDescription()
Reads a System.ComponentModel.DescriptionAttribute from an enum for an simple description reading.If no attribute is found on the enum value a ToString() is performed.
```c#
// For example, if we have the following enum:
using System.ComponentModel;
enum MyEnum
{
    [Description("My description 1")]
    Value1,
    [Description("My description 2")]
    Value2,
    Value3
}

// We could do something like:
Console.WriteLine(MyEnum.Value1.GetDescription()); // outputs: "My description 1"
Console.WriteLine(MyEnum.Value3.GetDescription()); // outputs: "Value3"

var v2 = MyEnum.Value2;
Console.WriteLine(v2.GetDescription()); // outputs: "My description 2"
```

### EnumExtensions.GetValues<T>()
Return an IEnumerable with all the values of the specified enum type
```c#
// For example, if we have the following enum:
enum MyEnum
{
    Value1,
    Value2,
    Value3
}

// We could do something like:
foreach(MyEnum val in EnumExtensions.GetValues<MyEnum>()) 
{
    Console.WriteLine(val.ToString()); 
}

// outputs:
// Value1
// Value2
// Value3

```
## IEnumerable Extensions
### IEnumerable<T>.Shuffle()
Randomizes the collection order
### IEnumerable<T>.PickRandom()
Gets a random item from the enumerable
### IEnumerable<T>.DistinctBy(selector)
Returns distinct elements from a sequence by using the specified selector. It works like IEnumerable<T>.Distinct(IEqualityComparer<TSource> comparer) from System.Linq but instead of the EqualityComparer an inline comparer is provided.

