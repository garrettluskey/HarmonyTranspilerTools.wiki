Replaces an entire function with another
```C#
void ReplaceMethod(MethodInfo method)
```

## Example
Let's say we have some compiled class with some method that we want to change the functionality of:
```C#
public class DummyCompiledClass
{
    public bool SomeMethod()
    {
        return false;
    }
}
```

In this example, let's change `return false` to `return true`.

To do this we need a couple of things, a transpiler and a method to replace this statement.

For the transpiler, we will be using macros to define it.

```C#
[HarmonyPatch(typeof(DummyCompiledClass))]
[HarmonyPatch("SomeMethod")]
public static class DummyHarmonyClass
{
    public static IEnumerable<CodeInstruction> Transpiler(IEnumerable<CodeInstruction> instr)
    {

    }
}
```

This transpiler will be called when `harmony.PatchAll()` is called.

As for the method we will use to replace, we will need a class preferably inheriting from the compiled class. _See [Caveats and Class Variables](https://github.com/garrettluskey/HarmonyTranspilerTools/wiki/Caveats-and-Class-Variables) for this reason_. This class will contain the method we want to use for replacement.

```C#
public class DummyModClass : DummyCompiledClass
{
    public bool ReplacementMethod()
    {
        return true;
    }
}
```

This class and method can be named anything as it will be referenced below in the transpiler. All we need to do in this example is to replace the current IL code from the **SomeMethod** method from **DummyCompiledClass** with the IL code from **ReplacementMethod** from **DummyModClass**. This is done by converting the MethodInfo of **ReplacementMethod** to IL code and then replaced in the transpiler.

```C#
[HarmonyPatch(typeof(DummyCompiledClass))]
[HarmonyPatch("SomeMethod")]
public static class DummyHarmonyClass
{
    public static IEnumerable<CodeInstruction> Transpiler(IEnumerable<CodeInstruction> instr)
    {
            MethodInfo replacementMethodInfo = typeof(DummyModClass).GetMethod("ReplacementMethod");
            
            ILTool tool = new ILTool(instr);
            tool.ReplaceMethod(info);

            return tool.instructions;
    }
}
```

Now after `harmony.PatchAll()` is called, **SomeMethod** will always return true.

## Example Code
```C#
using Harmony;
using HarmonyTranspilerTools;
// Remember to include the application you are patching

// Class from application you are modding
public class DummyCompiledClass
{
    public bool SomeMethod()
    {
        // Replace with true
        return false;
    }
}

public class DummyModClass : DummyCompiledClass
{
    public bool ReplacementMethod()
    {
        return true;
    }
}

[HarmonyPatch(typeof(DummyCompiledClass))]
[HarmonyPatch("SomeMethod")]
public static class DummyHarmonyClass
{
    public static IEnumerable<CodeInstruction> Transpiler(IEnumerable<CodeInstruction> instr)
    {
            MethodInfo replacementMethodInfo = typeof(DummyModClass).GetMethod("ReplacementMethod");
            
            ILTool tool = new ILTool(instr);
            tool.ReplaceMethod(info);

            return tool.instructions;
    }
}
```