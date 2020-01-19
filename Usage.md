Let's say we have some compiled class with some method that we want to change the functionality of. In this example, let's change ```C#
return false``` to ```C#
return true```

```C#
public class DummyCompiledClass
{
    public bool SomeMethod()
    {
        return false;
    }
}
```