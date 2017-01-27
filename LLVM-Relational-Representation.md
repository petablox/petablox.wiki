# LLVM Relational Representation
This document presents the schema used for representing a program written in the LLVM IR as a set of datalog relations.

# Table of Contents
+ [Control Flow](#control-flow)
+ [Types](#types)
+ [Global Variables](#global-variables)
+ [Aliases](#aliases)
+ [Functions](#functions)
+ [Instructions](#instructions)
    + [Terminator Instructions](#terminator-instructions)
    + [Binary Operation Instructions](#binary-operation-instructions)
    + [Vector Operation Instructions](#vector-operation-instructions)
    + [Aggregate Operation Instructions](#aggregate-operation-instructions)
    + [Memory Access and Addressing Operation Instructions](#memory-operation-instructions)
    + [Conversion Operation Instructions](#conversion-operation-instructions)
    + [Other Instructions](#other-operation-instructions)
+ [Other Information](#other-information)
    + [Attributes](#attributes)
        + [Function Attributes](#function-attributes)
        + [Parameter Attributes](#parameter-attributes)
    + [Calling Conventions](#calling-conventions)
    + [Linkage Types](#linkage-types)
    + [Atomic Memory Ordering Constraints](#orderings)
    + [Visibility Styles](#visibility-styles)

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

## Global Variables
This section outlines the relational schema for representing and LLVM IR Global Variable.
Documentation for Global Variables is located at: http://releases.llvm.org/3.8.1/docs/LangRef.html#global-variables

The relational schema for a Global Variable contains the following information:
+ A variable `id` is a Global Variable: `global_variable(id).`
+ The variable has a type, `ty`: `global_variable_type(id, ty).`
+ The variable has a name: `global_variable_type(id, name).`
+ The variable has an alignment of `n`: `global_variable_alignment(id, n).`
+ The [linkage type](#linkage-type) of the variable, `link`: `global_variable_linkage_type(id, link).`
+ The [visibility](#visibility) of the variable, `vis`: `global_variable_visibility(id, vis).`
+ The variable may be initialized to some `val`: `global_variable_initializer(id, val).`
+ The section, `sect`, that the variable is stored in: `global_variable_section(id, sect).`
+ The [thread-local mode](#thread-local-mode) of the variable, `mode`: `global_threadlocal_mode(id, mode).`
+ A Global Variable may be declared constant: `global_variable_constant(id).`

## Aliases
This section outlines the relational schema for an LLVM IR global alias.
Documentation for Aliases is located at: http://releases.llvm.org/3.8.1/docs/LangRef.html#aliases

The relational schema for an Alias contains the following information:
+ A global value `id` is an Alias: `alias(id).`
+ An Alias has a type, `ty`: `alias_type(id, ty).`
+ An Alias has a name: `alias_name(id, name).`
+ The [linkage type](#linkage-type) of the Alias, `link`: `alias_linkage_type(id, link).`
+ The [visibility](#visibility) of the Alias, `vis`: `alias_visibility(id, vis).`
+ An Alias, `id` has an aliasee, `aliasee`: `aliase_aliasee(id, aliasee).`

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

## Instructions
This section outlines the relational schema for representing the various LLVM IR Instructions.
Documentation for the LLVM Instruction set is located at: http://releases.llvm.org/3.8.1/docs/LangRef.html#instruction-reference

### Terminator Instructions
A basic block must end with a Terminator Instruction. This sub-section outlines the schema for representing terminator instructions.
+ [`ret`](http://releases.llvm.org/3.8.1/docs/LangRef.html#ret-instruction)

    A `ret` instruction with an `id` will produce the following relations:
    + `id` is a ret instruction: `ret_instruction(id).`
    + If the return type is `void`: `ret_instruction_void(id).`
    + Otherwise, the instruction returns `val`: `ret_instruction(id, val).`

+ [`br`](http://releases.llvm.org/3.8.1/docs/LangRef.html#br-instruction)

    A `br` instruction with an `id` will produce the following relations:
    + `id` is a `br` instruction: `br_instruction(id).`
    If the instruction is a conditional branch:
    + `id` is a conditional branch: `br_cond_instruction(id).`
    + The instruction has a condition, `cond`: `br_cond_instruction_condition(id, cond).`
    + If the condition is true, go to `true_label`: `br_cond_instruction_iftrue(id, true_label).`
    + If the condition is false, go to `false_label`: `br_cond_instruction_iffalse(id, false_label).`
    If the instruction is an unconditional branch:
    + `id` is an unconditional branch: `br_uncond_instruction(id).`
    + The branch goes to `label`: `br_uncond_dest(id, label).`

+ [`switch`](http://releases.llvm.org/3.8.1/docs/LangRef.html#switch-instruction)

    A `switch` instruction with an `id` will produce the following relations:
    + `id` is a switch instruction: `switch_instruction(id).`
    + The instruction has a condition, `cond`: `switch_instruction(id, cond).`
    + The instruction has a default `label`: `switch_instruction_default(id, label).`
    + The instruction has `n` cases: `switch_instruction_ncases(id, n).`
    + The `i`th case has a value, `val`: `switch_instruction_case_value(id, i, val).`
    + The `i`th case has a destination `label`: `switch_instruction_case_label(id, i, label).`

+ [`indirectbr`](http://releases.llvm.org/3.8.1/docs/LangRef.html#indirectbr-instruction)

    An `indirectbr` instruction with an `id` will produce the following relations:
    + `id` is an indirectbr instruction: `indirectbr_instruction(id).`
    + The instruction jumps to `address`: `indirectbr_instruction_address(id, addr).`
    + The instruction has `n` possible labels: `indirectbr_instruction_nlabels(id, n).`
    + The `i`th destination goes to `label`: `indirectbr_instruction_label(id, i, label).`

+ [`unreachable`](http://releases.llvm.org/3.8.1/docs/LangRef.html#unreachable-instruction)

    A `unreachable` instruction with an `id` will produce the following relations:
    + `id` is a unreachable instruction: `unreachable_instruction(id).`

### Binary Operation Instructions
This sub-section outlines the schema for representing binary operation instructions.
This sub-section will account for both Binary Operations and Bitwise Binary Operations.
Documentation for Binary Operation Instructions is located at: http://releases.llvm.org/3.8.1/docs/LangRef.html#binary-operations
and http://releases.llvm.org/3.8.1/docs/LangRef.html#bitwise-binary-operations

All binary operation instructions with an `id` and an operation, `op` will produce the following relations:
+ `id` is an `op` instruction: `op_instruction(id).`
+ The instruction has a first operand, `oper`: `op_instruction_first_operand(id, oper).`
+ The instruction has a second operand, `oper`: `op_instruction_second_operand(id, oper).`

For example, if the operation is `add`, the following relations would be produced:
+ `add_instruction(id).`
+ `add_instruction_first_opearnd(id, oper).`
+ `add_instruction_second_opearnd(id, oper).`

The valid operations are: `add`, `fadd`, `sub`, `fsub`, `mul`, `fmul`, `udiv`, `sdiv`, `fdiv`, `urem`, `srem`, `frem`,
`shl`, `lshr`, `ashr`, `and`, `or` and `xor`.

### Vector Operation Instructions
This sub-section outlines the schema for representing vector operation instructions.
+ [`extractelement`](http://releases.llvm.org/3.8.1/docs/LangRef.html#extractelement-instruction)

    An `extractelement` instruction with an `id` will produce the following relations:
    + `id` is an extractelement instruction: `extractelement_instruction(id).`
    + The instruction is extracting an element from `vector`: `extractelement_instruction_base(id, vector).`
    + The instruction extracts from index, `i`: `extractelement_instruction_index(id, i).`

+ [`insertelement`](http://releases.llvm.org/3.8.1/docs/LangRef.html#insertelement-instruction)

    An `insertelement` instruction with an `id` will produce the following relations:
    + `id` is an insertelement instruction: `insertelement_instruction(id).`
    + The instruction is inserting an element into `vector`: `insertelement_instruction_base(id, vector).`
    + The instruction is inserting the value `val`: `insertelement_instruction_value(id, val).`
    + The instruction inserts at index, `i`: `insertelement_instruction_index(id, i).`

+ [`shufflevector`](http://releases.llvm.org/3.8.1/docs/LangRef.html#shufflevector-instruction)

    A `shufflevector` instruction with an `id` will produce the following relations:
    + `id` is a shufflevector instruction: `shufflevector_instruction(id).`
    + The instruction shuffles `vec1`: `shufflevector_instruction_first_vector(id, vec1).`
    + with `vec2`: `shufflevector_instruction_second_vector(id, vec2).`
    + The instruction accepts a vector mask, `mask`: `shufflevector_instruction_mask(id, mask).`

### Aggregate Operation Instructions
This sub-section outlines the schema for representing aggregate operation instructions.
+ [`extractvalue`](http://releases.llvm.org/3.8.1/docs/LangRef.html#extractvalue-instruction)

    An `extractvalue` instruction with an `id` will produce the following relations:
    + `id` is an extractvalue instruction: `extractvalue_instruction(id).`
    + The instruction is extracting a value from `agg`: `extractvalue_instruction_base(id, agg).`
    + The instruction accepts `n` indices: `extractvalue_instruction_nindices(id, n).`
    + The `i`th index has a value of `val`: `extractvalue_instruction_index(id, i, val).`

+ [`insertvalue`](http://releases.llvm.org/3.8.1/docs/LangRef.html#insertvalue-instruction)

    An `insertvalue` instruction with an `id` will produce the following relations:
    + `id` is an insertvalue instruction: `insertvalue_instruction(id).`
    + The instruction is inserting a value into `agg`: `insertvalue_instruction_base(id, agg).`
    + The instruction is inserting `val`: `insertvalue_instruction_value(id, val).`
    + The instruction accepts `n` indices: `insertvalue_instruction_nindices(id, n).`
    + The `i`th index has a value of `val`: `insertvalue_instruction_index(id, i, val).`

### Memory Operation Instructions
This sub-section outlines the schema for representing memory access and addressing operations.
+ [`alloca`](http://releases.llvm.org/3.8.1/docs/LangRef.html#alloca-instruction)

    An `alloca` instruction with an `id` will produce the following relations:
    + `id` is an alloca instruction: `alloca_instruction(id).`
    + The instruction has an alignment of `n`: `alloca_instruction_alignment(id, n).`
    + The instruction allocates a space of size `n`: `alloca_instruction_size(id, n).`
    + The instruction allocates space for type `ty`: `alloca_instruction_type(id, ty).`

+ [`load`](http://releases.llvm.org/3.8.1/docs/LangRef.html#load-instruction)

    A `load` instruction with an `id` will produce the following relations:
    + `id` is a load instruction: `load_instruction(id).`
    + The instruction has an alignment of `n`: `load_instruction_alignment(id, n).`
    + The instruction has an [ordering](#ordering) of `ord`: `load_instruction_ordering(id, ord).`
    + If the instruction is volatile: `load_instruction_volatile(id).`
    + The instruction loads from `addr`: `load_instruction_address(id, addr).`

+ [`store`](http://releases.llvm.org/3.8.1/docs/LangRef.html#store-instruction)

    A `store` instruction with an `id` will produce the following relations:
    + `id` is a store instruction: `store_instruction(id).`
    + The instruction has an alignment of `n`: `store_instruction_alignment(id, n).`
    + The instruction has an [ordering](#ordering) of `ord`: `store_instruction_ordering(id, ord).`
    + If the instruction is volatile: `store_instruction_volatile(id).`
    + The instruction stores the value `val`: `store_instruction_value(id, val).`
    + The instruction stores to `addr`: `store_instruction_address(id, addr).`

+ [`fence`](http://releases.llvm.org/3.8.1/docs/LangRef.html#fence-instruction)

    A `fence` instruction with an `id` will produce the following relations:
    + `id` is a fence instruction: `fence_instruction(id).`
    + The instruction has an [ordering](#ordering) of `ord`: `fence_instruction_ordering(id, ord).`

+ [`cmpxchg`](http://releases.llvm.org/3.8.1/docs/LangRef.html#cmpxchg-instruction)

    A `cmpxchg` instruction with an `id` will produce the following relations:
    + `id` is a cmpxchg instruction: `cmpxchg_instruction(id).`
    + The instruction has a sucess [ordering](#ordering) of `succ_ord`: `cmpxchg_instruction_success_ordering(id, succ_ord).`
    + The instruction has a failure [ordering](#ordering) of `fail_ord`: `cmpxchg_instruction_failure_ordering(id, fail_ord).`
    + If the instruction is volatile: `cmpxchg_instruction_volatile(id).`
    + The instruction modifies memory at `addr`: `cmpxchg_instruction_address(id, addr).`
    + The instruction compares the value at `addr` to `cmp`: `cmpxchg_instruction_cmp(id, cmp).`
    + If the comparison is equal, instruction writes `new` to `addr`: `cmpxchg_instruction_new(id, new).`

+ [`atomicrmw`](http://releases.llvm.org/3.8.1/docs/LangRef.html#atomicrmw-instruction)

    An `atomicrmw` instruction with an `id` will produce the following relations:
    + `id` is an atomicrmw instruction: `atomicrmw_instruction(id).`
    + The instruction has an [ordering](#ordering) of `ord`: `atomicrmw_instruction_ordering(id, ord).`
    + If the instruction is volatile: `atomicrmw_instruction_volatile(id).`
    + The isntruction applies the operation `op`: `atomicrmw_instruction_opeartion(id, op).`
    + The operand to the operation is `val`: `atomicrmw_instruction_value(id, val).` 
    + The instruction has an `addr` to modify: `atomicrmw_instruction_address(id, addr).`

+ [`getelementptr`](http://releases.llvm.org/3.8.1/docs/LangRef.html#getelementptr-instruction)

    A `getelementptr` instruction with an `id` will produce the following relations:
    +  `id` is a getelementptr instruction: `getelementptr_instruction(id).`
    + If the instruction is declared in bounds: `getelementptr_instruction_inbounds(id).`
    + The instruction refers to an element with base `addr`: `getelementptr_instruction_base(id, addr).`
    + The instruction has `n` indices: `getelementptr_instruction_nindices(id, n).`
    + The `i`th instruction has a value of `val`: `getelementptr_instruction_index(id, i, val).`

### Conversion Operation Instructions
This sub-section outlines the schema for representing conversion operations.

All conversion operation instructions with an `id` and an operation, `op` will produce the following relations:
+ `id` is an `op` instruction: `op_instruction(id).`
+ The instruction converts value `val`: `op_instruction_from(id, val).`
+ The instruction has a from type of `ty`: `op_instruction_from_type(id, ty).`
+ The instruction has a to type of `ty`: `op_instruction_to_type(id, ty).`

For example, if the operation is `trunc`, the following relations would be produced:
+ `trunc_instruction(id).`
+ `trunc_instruction_from(id, val).`
+ `trunc_instruction_from_type(id, i32).`
+ `trunc_instruction_to_type(id, i16).`

The valid operations are: `trunc`, `zext`, `sext`, `fptrunc`, `fpext`, `fptoui`, `fptosi`, `uitofp`, `sitofp`,
`ptrtoint`, `inttoptr`, `bitcast` and `addrspacae`.

### Other Operation Instructions
This sub-section outlines the relational schema for instructions that do not fall into other categories.
+ [`icmp`](http://releases.llvm.org/3.8.1/docs/LangRef.html#icmp-instruction)

    An `icmp` instruction with an `id` will produce the following relations:
    + `id` is an icmp instruction: `icmp_instruction(id).`
    + The instruction has the condition `cond`: `icmp_instruction_condition(id, cond).`
    + The instruction has a first operand, `oper`: `icmp_instruction_first_operand(id, oper).`
    + The instruction has a second operand, `oper`: `icmp_instruction_second_operand(id, oper).`

+ [`fcmp`](http://releases.llvm.org/3.8.1/docs/LangRef.html#fcmp-instruction)

    An `fcmp` instruction with an `id` will produce the following relations:
    + `id` is an fcmp instruction: `fcmp_instruction(id).`
    + The instruction has the condition `cond`: `fcmp_instruction_condition(id, cond).`
    + The instruction has a first operand, `oper`: `fcmp_instruction_first_operand(id, oper).`
    + The instruction has a second operand, `oper`: `fcmp_instruction_second_operand(id, oper).`

+ [`phi`](http://releases.llvm.org/3.8.1/docs/LangRef.html#phi-instruction)

    A `phi` instruction with an `id` will produce the following relations:
    + `id` is a phi instruction: `phi_instruction(id).`
    + The instruction has a type, `ty`: `phi_instruction_type(id, ty).`
    + The instruction has `n` pairs: `phi_instruction_npairs(id, n).`
    + The `i`th pair has a value of `val`: `phi_instruction_pair_val(id, i, val).`
    + The `i`th pair has a label of `label`: `phi_instruction_pair_label(id, i, label).`

+ [`select`](http://releases.llvm.org/3.8.1/docs/LangRef.html#select-instruction)

    A `select` instruction with an `id` will produce the following relations:
    + `id` is a select instruction: `select_instruction(id).`
    + The instruction selects based on condition, `cond`: `select_instruction_condition(id, cond).`
    + If the condition is true, select the `true_val`: `select_instruction_true(id, true_val).`
    + If the condition is false, select the `false_val`: `select_instruction_false(id, false_val).`

+ [`call`](http://releases.llvm.org/3.8.1/docs/LangRef.html#call-instruction)

    A `call` instruction with an `id` will produce the following relations:
    + `id` is a call instruction: `call_instruction(id).`
    + The function, `func`, being called: `call_instruction_function(id, func).`
    + If tail call optimizations can be used: `call_instruction_tail(id).`
    + The function return type, `ty`: `call_instruction_return_type(id, ty).`
    + For each [function attribute](#function-attributes), `attr`: `call_instruction_fn_attribute(id, attr).`
    + For each [return attribute](#parameter-attributes), `attr`: `call_instruction_return_attribute(id, attr).`
    + The `i`th argument, `arg`: `call_instruction_arg(id, i, arg).`
    + For each [parameter attribute](#parameter-attributes) for the `i`th argument, `attr`: `call_instruction_param_attribute(id, i, attr).`
    + The instruction [calling convention](#calling-conventions), `conv`: `call_instruction_calling_convention(id, conv).`
    + The function signature, `sig`: `call_instruction_signature(id, sig).`
    + If the instruction is a direct call: `direct_call_instruction(id).`
    + If the instruction is an indirect call: `indirect_call_instruction(id).`

+ [`va_arg`](http://releases.llvm.org/3.8.1/docs/LangRef.html#va-arg-instruction)    

    A `va_arg` instruction with an `id` will produce the following relations:
    + `id` is a va_arg instruction: `va_arg_instruction(id).`
    + The instruction type, `ty`: `va_arg_instruction_type(id, ty).`
    + The instruction points to an argument list, `arg`: `va_arg_instruction_va_list(id, arg).`

## Other Information
This section outlines the relations that are created to represent the various information that instructions might need.
This information includes attributes, calling convention, linkage type, ordering and visibility.

### Attributes
Attributes communicate additional information about either a function or a parameter. 
In the relational schema, an attribute is represented as a string. The string is the name of the attribute.

#### Function Attributes
The following are valid function attributes:
`alignstack`, `alwaysinline`, `builtin`, `cold`, `convergent`, `inaccessiblememonly`, 
`inaccessiblemem_or_argmemonly`, `inlinehint`, `jumptable`, `minsize`, `naked`, `nobuiltin`, 
`noduplicate`, `noimplicitfloat`, `noinline`, `nonlazybind`, `noredzone`, `noreturn`, 
`norecurse`, `nounwind`, `optnone`, `optsize`, `readnone`, `readonly`, `argmemonly`, 
`returns_twice`, `safestack`, `sanitize_address`, `sanitize_memory`, `sanitize_thread`, 
`ssp`, `sspreq`, `sspstrong` and `uwtable`

#### Parameter Attributes
Parameter attributes may be applied to any function parameter or return type.
The following are valid parameter attributes:
`zeroext`, `signext`, `inreg`, `byval`, `inalloca`, `sret`, `align`, `noalias`, 
`nocapture`, `nest`, `returned`, `nonnull`, `dereferenceable` and `dereferenceable_or_null`

### Calling Conventions
Functions and `call` instructions have an optional calling convention specification.
In the relational schema, a calling convention is represented as a string. The string is the name of the convention.
The following are valid calling conventions:
`ccc`, `fastcc`, `coldcc`, `cc 10`, `cc 11`, `webkit_jscc`, `anyregcc`, `preserve_mostcc`, `preserve_allcc`,
`swiftcc` and `cxx_fast_tlscc`.

### Linkage Types
All global variables and functions have a linkage type. 
In the relational schema, a linkage type is represented by a string. The string is the name of the type.
The following are valid linkage types:
`private`, `internal`, `available_externally`, `linkonce`, `weak`, `common`, `appending`, `extern_weak`,
`linkonce_odr`, `weak_odr` and `external`.

### Orderings
Atomic instructions take an ordering parameter that determine synchronization.
In the relational schema, an ordering is represented as a string. The string is the name of the ordering constraint.
The following are valid ordering constraints:
`unordered`, `monotonic`, `acquire`, `release`, `acq_rel` and `seq_cst`.

### Visibility Styles
All global variables and functions have a visibility style.
In the relational schema, a visibility style is represented as a string. The string is the name of the style.
The following are valid visibility styles:
`default`, `hidden` and `protected`.
