## Variables

Variables are stored in opcodes as _FieldInfo_. Any variable used by a search or replace method is replaced with an existing variable in the transpiler code instructions if they have the same names. These variables can be modified in the ILTool, as the variables from the transpiler code instructions are recorded in the constructor.


### Class public variables
- If possible, inherit from the class you are trying to patch. This allows access to all public variables so redefinition can be avoided. Otherwise, treat public variables as private and refer to **Class private variables**.
### Class private variables
- Private variables must have the same name as the variable used in the method you are patching. Defined variables from the patching class are replaced by variables with the same name from the class being patched.


## Parameters

Parameters do not need to match the method you are patching. A parameter can be used to replace the definition of a variable. It is recommended to define an instance/class variable for reuse.