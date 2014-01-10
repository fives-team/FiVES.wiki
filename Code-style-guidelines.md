Code style helps reading each others code. Please add new guidelines as you see fit, but announce changes on the mailing list. Also for each guideline, please write a short explanation why it is useful.

# General guidelines

**Keep lines short (under 120 characters)**

This helps to read code on the laptop screens which are much narrower than desktop screens. When viewing diffs, screen must be able to contain twice the length of the line, which is 240. Even desktop screens are not always able to display so many characters per line. For rules on how to break longs lines - see respective languages guidelines.

# C# guidelines

**Use `CamelCase` for all methods, properties and public/internal fields. Use `camelCase` for the all private fields.**

This is a convention in C#.

Example:

```c#
public void PublicMethod(...) { ... }
internal void InternalMethod(...) { ... }
private void PrivateMethod(...) { ... }

public string MyPublicProperty { get; }
internal string MyInternalProperty { get; }
private string MyPrivateProperty { get; }

public string MyPublicField;
internal string MyInternalField;
private string myPrivateField; // camelCase!
```

# JavaScript guidelines