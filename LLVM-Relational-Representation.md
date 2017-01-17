## Control Flow
This section discusses how to represent the control flow of an LLVM program using a relational schema.
Control flow is represented as a series of basic blocks. Within each basic block is a series of instructions.
The following relations are used to represent the control flow:
+ A basic block with an `id` has an entry instruction, `inst`: `basicblock_entry(id, inst).`
+ A basic block with an `id` has an exit instruction, `inst`: `basicblock_exit(id, inst).`
+ A basic block with an `id` has a predecessor block, `pred`: `basicblock_pred(id, pred).`
+ An instruction, `inst`, has a basic block, `bb`: `instruction_basicblock(inst, bb).`
+ An instruction `inst` has a sucessor, `next`: `instruction_next(inst, next).`

## Types
This section outlines the relational schema for representing the LLVM IR type system. 
Documentation for the type system itself is located at: http://releases.llvm.org/3.8.1/docs/LangRef.html#type-system.

+ [Void Type](http://releases.llvm.org/3.8.1/docs/LangRef.html#void-type)

    The Void Type has no value. It is represented in the relational schema as the string: `void`.

+ [Function Type](http://releases.llvm.org/3.8.1/docs/LangRef.html#function-type)

    The Function Type is analogous to a function signature. The relational schema for a Function Type contains the following information:
    + A type with `id` is a Function Type: `fn_type(id).`
    + A Function Type can accept variable arguments: `fn_type_varargs(id).`
    + A Function Type has a return type of `ty`: `fn_type_return(id, ty).`
    + A Function Type accepts `n` parameters: `fn_type_nparams(id, n).`
    + The `i`th parameter of a Function Type has a type of `ty`: `fn_type_param(id, i, ty).`

+ [Integer Type](http://releases.llvm.org/3.8.1/docs/LangRef.html#integer-type)

    The Integer Type is represented in the relational schema as `iN` where `N` is the width of the integer, in bits.

+ [Floating Point Type](http://releases.llvm.org/3.8.1/docs/LangRef.html#floating-point-types)

    The Floating Point Type is represented in the relational schema as one of the following strings:
    + `half` - a 16-bit floating point value
    + `float` - a 32-bit floating point value
    + `double` - a 64-bit floating point value
    + `fp128` - 128-bit floating point value (112-bit mantissa)
    + `x86_fp80` - 80-bit floating point value (X87)
    + `ppc_fp128` - 128-bit floating point value (two 64-bits)

+ [Pointer Type](http://releases.llvm.org/3.8.1/docs/LangRef.html#pointer-type)

    The Pointer Type is used to specify a memory location. The relational schema for a Pointer Type contains the following information:
    + A type with `id` is a Pointer Type: `pointer_type(id).`
    + A Pointer Type has a component with type `ty`: `pointer_type_component(id, ty).`
    + A Pointer Type can be in a specific address space, `addr`: `pointer_type_addr_space(id, addr).`

+ [Vector Type](http://releases.llvm.org/3.8.1/docs/LangRef.html#vector-type)

    The relational schema for a Vector Type contains the following information:
    + A type with `id` is a Vector Type: `vector_type(id).`
    + A Vector Type contains `n` components: `vector_type_size(id, n).`
    + A Vector Type contains components of type `ty`: `vector_type_component(id, ty).`

+ [Label Type](http://releases.llvm.org/3.8.1/docs/LangRef.html#label-type)

    The Label Type is represented by the following relation: `label(id).`

+ [Array Type](http://releases.llvm.org/3.8.1/docs/LangRef.html#array-type)

    The relational schema for an Array Type contains the following information:
    + A type with `id` is an Array Type: `array_type(id).`
    + An Array Type contains `n` components: `array_type_size(id, n).`
    + An Array Type contains components of type `ty`: `array_type_component(id, ty).`

+ [Structure Type](http://releases.llvm.org/3.8.1/docs/LangRef.html#structure-type)

    The Structure Type represents a collection of data members together in memory. The relational schema for a Structure Type contains the following information:
    + A type with `id` is a Structure Type: `struct_type(id).`
    + A Structure Type may have a name: `struct_type(id, name).`
    + A Structure Type may be [opaque](http://releases.llvm.org/3.8.1/docs/LangRef.html#opaque-structure-types): `opaque_struct_type(id).`
    + A Structure Type has `n` fields: `struct_type_nfields(id, n).`
    + The `i`th field of a Structure Type has type `ty`: `struct_type_field(id, i, ty).`

## Functions
This section outlines the relational schema for representing an LLVM IR Function. 
Documentation for LLVM Functions is located at: http://releases.llvm.org/3.8.1/docs/LangRef.html#functions

The relational schema for a Function contains the following information:
+ The Function can be define as `id`: `function(id).`
+ The Function has a type (signature), `ty`: `function_type(id, ty).`
+ The name of the Function: `function_name(id, name).`
+ The Function [linkage type](#linkage-type), `link`: `function_linkage_type(id, link).`
+ The Function [visibility](#visibility), `vis`: `function_visibility(id, vis).`
+ A [calling convention](#calling-convention), `conv`: `function_calling_convention(id, conv).`
+ If the Function has an unnamed address: `function_unnamed_addr(id).`
+ The Function has an alignment of `n`: `function_alignment(id, n).`
+ If applicable, the garbage collector: `function_gc(id, gc).`
+ The Function may have a personality function, `fn`: `function_pers_fn(id, fn).`
+ For each [function attribute](#function-attribute), `attr`: `function_attribute(id, attr).`
+ For each [return attribute](#parameter-attribute), `attr`: `function_return_attribute(id, attr).`
+ The Function may be in custom section, `sect`: `function_section(id, sect).`
+ The `i`th parameter of the Function has a `param_id`: `function_param(id, i, param_id).`
+ For each [parameter attribute](#parameter-attribute) of the `i`th parameter, `attr`: `function_param_attr(id, i, attr).`
+ The Function has `n` parameters: `function_nparams(id, n).`


