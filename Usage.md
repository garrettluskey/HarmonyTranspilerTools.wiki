These tools are for strict use within the transpiler method. All modifications to the IL instructions are done internally to the ILTool `instructions` property. To apply modifications simply return the `instructions` from your ILTool instance.

## ILTool Methods

```C#
/// <summary>
/// Replaces an entire function with another
/// </summary>
/// <param name="method">Method used for replacement</param>
void ReplaceMethod(MethodInfo method)

/// <summary>
/// Places additional CodeBlock statements after all instances of codeBlockToFind statements.
/// </summary>
/// <param name="codeBlockToFind">Code block to search for in instructions list</param>
/// <param name="additionCodeBlock">Code block to add in instructions list</param>
/// <remarks>This method removes entry nop and void return from additionCodeBlock statements</remarks>
void AddCodeBlockAfter(MethodInfo codeBlockToFind, MethodInfo additionCodeBlock)

/// <summary>
/// Places additional CodeBlock statements before all instances of codeBlockToFind statements.
/// </summary>
/// <param name="codeBlockToFind">Code block to search for in instructions list</param>
/// <param name="additionCodeBlock">Code block to add in instructions list</param>
/// <remarks>This method removes entry nop and void return from additionCodeBlock statements</remarks>
AddCodeBlockBefore(MethodInfo codeBlockToFind, MethodInfo additionCodeBlock)

/// <summary>
/// Replaces all instances of codeBlockToFind with replacementCodeBlock
/// </summary>
/// <param name="codeBlockToFind"></param>
/// <param name="replacementCodeBlock"></param>
void ReplaceAllCodeBlocks(MethodInfo codeBlockToFind, MethodInfo replacementCodeBlock)

/// <summary>
/// Removes given code block from instructions
/// </summary>
/// <param name="codeBlockToFind">Code block to remove for in instructions list</param>
/// <remarks>This method removes entry nop and void return from codeBlockToFind statements</remarks>
void RemoveCodeBlock(MethodInfo codeBlockToRemove)
```