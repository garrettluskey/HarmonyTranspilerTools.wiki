Remove all instances of codeBlockToFind from instructions.
```C#
void RemoveCodeBlock(MethodInfo codeBlockToRemove)
```
Caution: Avoid removing all return statements. A method not returning may cause unintentional issues. This is being looked into ([Issue 1](https://github.com/garrettluskey/HarmonyTranspilerTools/issues/1)).

Works similarly to [Replace Code Blocks](https://github.com/garrettluskey/HarmonyTranspilerTools/wiki/Replace-Code-Blocks). Replaces codeBlockToRemove with an empty set of instructions.