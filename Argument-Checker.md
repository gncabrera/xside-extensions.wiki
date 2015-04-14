# Argument Checker

The checker is a simple way to check for arguments before using them. All the following checks raise a System.ArgumentException whith the specified message and parameter name when the check fails.


## Argument checking for methods
```c#
public void MyMethod(string stringArg, MyObject objArg, List<int> listArg) {
	Check.String.IsNotEmptyOrNull(stringArg);
    Check.Object.IsNotNull(objArg);
    Check.Enumerable.HasElements(listArg, 50);
    
    // Start using arguments without problem...
}
```


## String checker

### Check.String.IsNotEmptyOrNull(string)

If the provided value is empty or null, a System.ArgumentException is raised with a specified error message and the name of the parameter that causes this exception.

### Check.String.IsNotNullOrWhiteSpace(string)
If the provided value is empty, null or consists only of white-space characters, a System.ArgumentException is raised with a specified error message and the name of the parameter that causes this exception.

## Dictionary checker
### Check.Dictionary.HasKey(Dictionary<,>, key)
If the provided dictionary is null, it doesn't contain the key or the key itself is null, a System.ArgumentException is raised with a specified error message and the name of the parameter that causes this exception.

## Enumerable checker
### Check.Enumerable.HasElements(IEnumerable)
If the provided enumerable is null, a System.ArgumentNullException is raised. If the provided enumerable is empty, a System.ArgumentException is raised with the specified error message and the name of the parameter that causes this exception.

### Check.Enumerable.HasElements(IEnumerable, int size)
If the provided enumerable is null, a System.ArgumentNullException is raised. If the provided enumerable does not contain the specified amount of elements, a System.ArgumentException is raised with the specified error message and the name of the parameter that causes this exception.

## Object checker
### Check.Object.IsNotNull(object)
If the provided object is null, a System.ArgumentNullException is raised with a specified error message and the name of the parameter that causes this exception.
