Harmony Transpiler Tools is an easy to use IL instruction editor with features for the patching library [Harmony](https://github.com/pardeike/Harmony).

## Features

Replace an entire function with another
```C#
public void ReplaceMethod(MethodInfo method)
```

***

Place additional CodeBlock statements after all instances of codeBlockToFind statements.
```C#
public void AddCodeBlockAfter(MethodInfo codeBlockToFind, MethodInfo additionCodeBlock)
```

***

Place additional CodeBlock statements before all instances of codeBlockToFind statements.
```C#
public void AddCodeBlockBefore(MethodInfo codeBlockToFind, MethodInfo additionCodeBlock)
```

***

Replace all instances of codeBlockToFind with replacementCodeBlock.
```C#
public void ReplaceAllCodeBlocks(MethodInfo codeBlockToFind, MethodInfo replacementCodeBlock)
```

***

Remove all instances of codeBlockToFind from instructions.
```C#
public void RemoveCodeBlock(MethodInfo codeBlockToRemove)
```

## [Example](https://github.com/garrettluskey/HarmonyTranspilerTools/wiki/Replace-Code-Blocks#example)
