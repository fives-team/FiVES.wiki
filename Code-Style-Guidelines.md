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

**When breaking method signatures over multiple lines, position first argument in each line on the same column as the first line.**

It is easier to read such format as one doesn't need to search for the beginning of the argument list on the next line.

Example:

```c#
void MyFuncWithAVeryLongSignature(int intParamWithLongName, bool boolParamWithLongName,
                                  float floatParamWithLongName,
                                  string stringParamWithLongName)
{
    ...
}
```

**Keep number of arguments for a function under 4. If more functions are necessary, please use a dedicated struct.**

It is hard to keep in mind more than 4 parameter names and types and their relative order. 

Example:

```c#
struct AnimationParams {
    public float StartFrame;
    public float EndFrame;
    public int Cycles;
    public float Speed;
}

public KeyframeAnimation(string name, AnimationParams params) { ... }

// Usage example
var myAnimParams = new AnimationParams { StartFrame = 1f, EndFrame = 2f, Cycles = 20, Speed = 1f };
new KeyframeAnimation("myAnim", myAnimParams);
```

# JavaScript guidelines