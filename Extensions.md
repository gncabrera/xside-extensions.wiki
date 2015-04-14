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



