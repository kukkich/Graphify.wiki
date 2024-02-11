Welcome to the Graphify wiki!
# Code style
## Порядок расположения членов в классе
```C#
public class Template
{
    // Constant Fields
    public const int PublicConstant = 1;
    protected const int ProtectedConstant = 2;
    private const int PrivateConstant = 3;

    // Fields
    public static int PublicStaticField;
    public int PublicField;
    protected static int ProtectedStaticField;
    protected int ProtectedField;
    private static int PrivateStaticField;
    private static readonly int PrivateStaticReadonlyField = 9;
    private readonly int _privateReadonlyField = 8;
    private int _privateField;

    // Constructors
    public Template()
    {
        
    }

    // INTERFACE IMPLEMENTATIONS (if any)
    // e.g., public void SomeMethod() { }

    // Properties
    public static int PublicStaticProperty { get; set; }
    public int PublicProperty { get; set; }
    protected static int ProtectedStaticProperty { get; set; }
    protected int ProtectedProperty { get; set; }
    private static int PrivateStaticProperty { get; set; }
    private int PrivateProperty { get; set; }

    // INDEXERS (if any)
    // public int this[int index] { get { return 0; } set { } }

    // Methods 
    public static void PublicStaticMethod() { }
    public void PublicMethod() { }
    protected static void ProtectedStaticMethod() { }
    protected void ProtectedMethod() { }
    private static void PrivateStaticMethod() { }
    private void PrivateMethod() { }
}
```
## Используйте ранний выход из метода для лучшей читаемости
### Плохой вариант:
```
public void BadMethod()
{
    var result = DoSomething();

    if (result.IsSucceed)
    {
        // method continue
        // ...
    }
    throw new Exception();
    // or return something
}
```
### Правильный вариант:
public void GoodMethod()
{
    var result = DoSomething();
    if (!result.IsSucceed)
    {
        throw new Exception();
        // or return something
    }

    // method continue
    // ...
}