Places additional CodeBlock statements after all instances of codeBlockToFind statements.
```C#
void AddCodeBlockAfter(MethodInfo codeBlockToFind, MethodInfo additionCodeBlock)
```

Places additional CodeBlock statements before all instances of codeBlockToFind statements.
```C#
void AddCodeBlockBefore(MethodInfo codeBlockToFind, MethodInfo additionCodeBlock)
```

Works similarly to [Replace Code Blocks](https://github.com/garrettluskey/HarmonyTranspilerTools/wiki/Replace-Code-Blocks). Instead of replacing, these methods add the statements from additionCodeBlock before or after all instances of the statements in codeBlockToFind.