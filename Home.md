
# PDG Specification (Version 1.0.1) (4/5/2021)


## PDG

The Program Dependency Graph (PDG) is a graphical representation of salient portion of the LLVM IR of a program; it is composed of PDG nodes and PDG edges. We use a TYPE_SUBTYPE naming convention for PDG nodes and PDG edges. We define two properties that we will use below:
* AllDisjoint(...) : The specified sets are disjoint
* Universe(...) = \<UNIV\> : The union of specified sets is the set \<UNIV\>

## Nodes
### Node Types Summary

The different types/subtypes of PDG nodes are listed below. 

```c
INST_FUNCALL,
INST_RET,
INST_BR,
INST_OTHER,         // In the future, we may break out INST_INDBR and INST_SWITCH to capture the other types of brnachign intructions in LLVM

VAR_STATICGLOBAL    // LLVM denotes global variables as a global with "common" linkage
VAR_STATICMODULE,   // LLVM denotes module variables as a global with "internal" linkage
VAR_STATICFUNCTION, // LLVM denotes function static variables as a global with "internal" linkage
VAR_OTHER           // In the future we may also call out VART_STACK and VAR_HEAP

ANNOTATION_VAR,   
ANNOTATION_GLOBAL,
ANNOTATION_OTHER, 

FUNCTIONENTRY,

PARAM_FORMALIN,   
PARAM_FORMALOUT, 
PARAM_ACTUALIN,  
PARAM_ACTUALOUT
```
---
### Node Definitions

We define each node type/sub-type below, and provide an example for each.

#### Instructions
***
Description: The PDG nodes representing LLVM instructions have the type \<INST\>_. For convenience we create separate subtypes for some instructions, and the rest are included in other.
***
**INST_FUNCALL**
Description: Represents an LLVM _call_ instruction.
Example: 

**INST_RET**
Description:  Represents an LLVM _ret_ instruction.

**INST_BR**
Description:  Represents an LLVM _br_ instruction.

**INST_OTHER**
Description:  Represents all other LLVM instructions not specified above.

#### Variables
***
* Description: Variable nodes denote where memory is allocated and have the type \<VAR\>_. Each type of variable node is disjoint and the union of each type is the universe of possible variable nodes.             
***
**VAR_STATICGLOBAL**
Description: Represents the allocation site for a _global_ variable.

**VAR_STATICMODULE**
Description: Represents the allocation site for a _static global_ variable.

**VAR_STATICFUNCTION**
Description: Represents the allocation site for a _static function_ variable.

**VAR_OTHER**
Description: Represents a variable allocation site not captured by VAR_STATICGLOBAL, VAR_STATICMODULE, or VAR_STATICFUNCTION.

#### Annotations
***
* Description: Annotation nodes denote LLVM annotations and have the type \<ANNOTATION\>_. Each annotation type is disjoint and the union of annotation types gives the universe of possible annotation nodes. 
***
**ANNOTATION_VAR**
Description: Represents the annotation of a variable.

**ANNOTATION_GLOBAL**
Description: Represents the annotation of a function.

**ANNOTATION_OTHER**
Description: Represents an annotation not captured by ANNOTATION_VAR or ANNOTATION_GLOBAL.

### Function Entry
**FUNCTIONENTRY**
Description: Defines an entry point to a function where all incoming data and control flow passes through.

### Parameters
***
* Description: Parameter nodes denote Formal input/output parameters or actual input/output parameters and have the type \<PARAM\>_. These parameter types are disjoint and the union of their types is the universe of possible parameter types.           
***
**PARAM_FORMALIN**
Description: Denotes a formal input parameter associated with a function definition.

**PARAM_FORMALOUT**
Description: Denotes a formal output parameter associated with a function definition that appears when a PARAM_FORMALIN node is modified inside the function body.

**PARAM_ACTUALIN**
Description: Denotes an actual parameter associated with a function call.

**PARAM_ACTUALOUT**
Description: Denotes an actual output parameter associated with a function call that appears when a PARAM_ACTUALIN node is modified during the function call.

## Node Type Properties

Listed below are some useful properties of PDG node types and subtypes. Recall that AllDisjoint(<set<sub>1</sub>>, <set<sub>2</sub>>, ..., <set<sub>n</sub>>) indicates the set(s) specified are disjoint, meaning their intersection is empty. Universe(<set<sub>1</sub>>, <set<sub>2</sub>>, ..., <set<sub>n</sub>>) results in the union of the specified set(s).

***  
   * Universe(INST_FUNCALL, INST_RET, INST_BR, INST_OTHER) = INST
   * Universe(VAR_STATICGLOBAL, VAR_STATICFUNCTION, VAR_STATICMODULE, VAR_OTHER) = VAR
   * Universe(ANNOTATION_VAR, ANNOTATION_GLOBAL, ANNOTATION_OTHER) = ANNOTATION
   * Universe(PARAM_FORMALIN, PARAM_FORMALOUT, PARAM_ACTUALIN, PARAM_ACTUALOUT) = PARAM
   * Universe(INST, VAR, ANNOTATION, FUNCTIONENTRY, PARAM) = PDGNODES
   * AllDisjoint(INST_FUNCALL, INST_RET, INST_BR, INST_INDBR, INST_SWITCH, INST_OTHER) 
   * AllDisjoint(VAR_STATICGLOBAL, VAR_STATICFUNCTION, VAR_STATICMODULE, VAR_STACK, VAR_HEAP)
   * AllDisjoint(ANNOTATION_VAR, ANNOTATION_GLOBAL, ANNOTATION_OTHER)
   * AllDisjoint(PARAM_FORMALIN, PARAM_FORMALOUT, PARAM_ACTUALIN, PARAM_ACTUALOUT)
   * AllDisjoint(INST, VAR, ANNOTATION, FUNCTIONENTRY, PARAM)
***


## Edges 

### Edge Types Summary
We summaizee the PDG edge types below.
```c
	CONTROLDEP_CALLINV,
	CONTROLDEP_CALLRET,
	CONTROLDEP_ENTRY,
	CONTROLDEP_BR,
	CONTROLDEP_OTHER,

	DATADEP_DEFUSE,
	DATADEP_RAW,
	DATADEP_READ,
	DATADEP_RET,
	DATADEP_ALIAS,

	ANNO_FUNC,
	ANNO_VAR,
        ANNO_OTHER,

        VARDEP_STATIC, // Propose changing GLOBAL_DEP to VARDEP_STATIC
        VARDEP_OTHER,  

	PARAMETER_IN,
	PARAMETER_OUT,
	PARAMETER_FIELD,
```

## Edge Definitions
### Control Dependency Edges
***
* Description: Control dependency edges are used to indicate that the execution of the destination node depends on the execution of the source node and have type: \<CONTROLDEP\>_. Every instruction node is reachable from the FUNC_ENTRY node through CONTROLDEP_* edges. Additionally, every instruction in the function body that is not guarded is directly reachable from the FUNC_ENTRY node through CONTROLDEP_* edges.  Each type of CONTROLDEP edge is disjoint and the union of each type is the universe of possible CONTROLDEP edges. 
* **Line**: Black solid line with label {CONTROLDEP_[TYPE]}.
***
**CONTROLDEP_CALLINV**
Description: CONTROLDEP_CALLINV edge connects an INST_FUNCALL node with the FUNCTIONENTRY node of callee. It indicates the control flow transition from the caller to callee.

**CONTROLDEP_CALLRET**
Description: CONTROLDEP_CALLRET edge connects an INST_RET node with the corresponding INST_FUNCALL of the caller. It indicates the control flow transition from the callee back to the caller.

**CONTROLDEP_ENTRY**
Description: Connects the FUNCTIONENTRY node with the first Inst_[TYPE] node inside each basic block not guarded by a control construct inside the function body.

**CONTROLDEP_BR**
Description: Connects an INST_BR node to the control-dependent basic block(s)'s first Inst_[TYPE] node.

**CONTROLDEP_OTHER**
Description: Captures control dependencies not captured by the above.


### Data Dependency Edges
***
* Description: Data dependency edges are used to indicate that the source node refers to data used by the destination node and have type: \<DATADEP\>_. Each type of DATADEP edge is disjoint and the union of each type is the universe of possible DATADEP edges. 
* **Line**: Black dotted line with label {DATADEP_[TYPE]}.
***
**DATADEP_DEFUSE**
Description: DATADEP_DEFUSE edge connects a def node (Either an Inst_[Type] or VAR_[Type]) and use node (INST_[Type]). It is directly computed from the LLVM def-use chain.

**DATADEP_RAW**
Description: DATA_RAW connects two Inst_[Type] nodes with read-after-write dependence. This is flow-sensitive. We use memory dependency LLVM pass to compute this information.

**DATADEP_READ**
Description: DATA_READ connects two nodes where the source Inst_[Type] node and destination Inst_[Type] node both read the same memory.

**DATADEP_RET**
Description: DATA_RET edge connects the return value from an Inst_[Type] node to the corresponding INST_FUNCALL node in the caller function. It indicates the data flow from the return instruction to the call instruction

**DATADEP_ALIAS**
Description: DATA_ALIAS edge connects two nodes that have may_alias relations. Note that if two nodes n1 and n2 have may_alias relation, then there are two DATA_ALIAS edges exist between them, one from n1 to n2 and one from n2 to n1. This is because the alias relation is bidirectional.

### Annotations
***
* Description: Annotation Nodes are connected to other nodes with \<ANNO\>_ edge type. Each type of ANNO edge is disjoint and the union of each type is the universe of possible ANNO edges.
* **Line**:  green dash line with label ANNO_[TYPE]}.
***

**ANNO_FUNC**
Description: Connects ANNOTATION nodes to FUNCTIONENTRY nodes.

**ANNO_VAR**
Description: Connects ANNOTATION to VAR nodes.

**ANNO_OTHER**
Description: Connects a node to an unused annotation type.

### Variables
***
**Line**: Unknown.
***
**VARDEP_STATIC**
Description: Connects static variable nodes to their first use by an instruction node.

**VARDEP_OTHER**
Description: Connects other variable nodes to their first use by an instruction node.


### Parameter Tree Edges
***
* Description: Parameter tree edges show data flow from the caller to callee and vice versa denoted with type: \<PARAMETER\>_. Each type of PARAMETER edge is disjoint and the union of each type is the universe of possible PARAMETER edges. 
* **Line**: Blue dash line with label {PARAMETER_[TYPE]}.
***

**PARAMETER_IN**
Description: PARAMETER_IN edge represents interprocedural data flow from caller to the callee. It connects 

1. actual_parameter_in_tree node and formal_in tree nodes

2. formal_in_tree node and the IR variables that correspond to these formal_in_tree nodes in the callee. 

**PARAMETER_OUT**
Description: edge represents data flow from callee to caller. It connects

1. arguments modified in callee to formal_out_tree node.

2. formal_out_tree node to actual_out_tree node. 

3. actual_out_tree node to the modified variable in the caller.

**PARAMETER_FIELD**
Description: PARAMETER_FIELD edge connects a parent parameter tree node to a child parameter tree node. 

## Node Type Properties

Listed below are some useful properties of PDG node types and subtypes. Recall that AllDisjoint(<set<sub>1</sub>>, <set<sub>2</sub>>, ..., <set<sub>n</sub>>) indicates the set(s) specified are disjoint, meaning their intersection is empty. Universe(<set<sub>1</sub>>, <set<sub>2</sub>>, ..., <set<sub>n</sub>>) results in the union of the specified set(s).

***  
   * Universe(CONTROLDEP_CALLINV, CONTROLDEP_CALLRET, CONTROLDEP_ENTRY, CONTROLDEP_BR, CONTROLDEP_OTHER) = CONTROLDEP
   * Universe(DATADEP_DEFUSE, DATADEP_RAW, DATADEP_READ, DATADEP_RET, DATADEP_ALIAS) = DATADEP
   * Universe(ANNO_FUNC, ANNO_VAR, ANNO_OTHER) = ANNO
   * Universe(VARDEP_STATIC, VARDEP_OTHER) = VARDEP
   * Universe(PARAMETER_IN, PARAMETER_OUT, PARAMETER_FIELD) = PARAMETER
   * Universe(CONTROLDEP, DATADEP, ANNO, VARDEP, PARAMETER) = PDGEDGES
   * AllDisjoint(CONTROLDEP_CALLINV, CONTROLDEP_CALLRET, CONTROLDEP_ENTRY, CONTROLDEP_BR, CONTROLDEP_OTHER) 
   * AllDisjoint(DATADEP_DEFUSE, DATADEP_RAW, DATADEP_READ, DATADEP_RET, DATADEP_ALIAS) 
   * AllDisjoint(ANNO_FUNC, ANNO_VAR, ANNO_OTHER)
   * AllDisjoint(VARDEP_STATIC, VARDEP_OTHER)
   * AllDisjoint(PARAMETER_IN, PARAMETER_OUT, PARAMETER_FIELD)
   * AllDisjoint(CONTROLDEP, DATADEP, ANNO, VARDEP, PARAMETER)
***



## Example Program

We use the following example to demonstrate all edges in PDG.

```c
#include <string.h>

 char __attribute__((annotate("sensitive"))) *key ;
 char *ciphertext;
 unsigned int i;

void greeter (char *str, int* s) {
     char* p = str;
     printf("%s\n", p);
     printf(", welcome!\n");
     *s = 15;
 }

 void initkey (int sz) {
     key = (char *) (malloc (sz));
     // init the key randomly; code omitted
     for (i=0; i<sz; i++) key[i]= 1;
 }

int encrypt (char *plaintext, int sz) {
     ciphertext = (char *) (malloc (sz));
     for (i=0; i<sz; i++)
         ciphertext[i]=plaintext[i] ^ key[i];
     return sz;
 }

 int main (){
     int age = 10;
     char __attribute__((annotate("sensitive"))) username[20], text[1024];
     printf("Enter username: ");
     scanf("%19s",username);
     greeter(username, &age);
     printf("Enter plaintext: ");
     scanf("%1023s",text);

     initkey(strlen(text));
     int sz = encrypt(text, strlen(text));
     printf("Cipher text: ");
     for (i=0; i<strlen(text); i++)
         printf("%x ",ciphertext[i]);
     printf("encryption length: %d", sz);
     return 0;
 }
```

### CONTROLDEP

**Description**:

CONTROLDEP edges are consists of five subtypes:

1. CONTROLDEP_ENTRY
2. CONTROLDEP_BR
3. CONTROLDEP_IND_BR
4. CONTROLDEP_CALLINV
5. CONTROLDEP_CALLRET
6. CONTROLDEP_SWITCH

**Line**: Black solid line with label {CONTROLDEP_[TYPE]}.

### CONTROLDEP Edges Properties

- Every instruction node should be reachable from the FUNC_ENTRY node through CONTROLDEP_* edges.
- **Assertion**: every instruction in the function body that are not in control blocks is directly reachable from the FUNC_ENTRY node through CONTROLDEP_* edges. Control dependence edge preserves the control structure inside a function when there is no goto statement in the program.

### Case 1: **CONTROLDEP_ENTRY**

**Description:**

Connects the function entry node with all the instructions in the function body.




---

**Edge type**: CONTROLDEP_ENTRY

**From node**: FunctionEntry, **IR Instruction:** \<Function Declaration\>,  **IR line number**: \<Function Label LN\>, **Source line number**: \<Function Definition LN\>

**To node**: INST_\<Kind\>, **IR Instruction**: \<Instruction\>,  **IR line number**: \<Instruction LN\>, **Source line number**: \<Statement LN\>

---
## Example

**Fill in line numbers for Function Entry **

**From node**: ENTRY, **IR Instruction:** N/A,  **IR line number**: N/A, **Source line number**: N/A

**To node**: INST, **IR Instruction**: ret i32 %12, !dbg !92,  **IR line number**: 140, **Source line number**: 26

**Example**

![control_dep_entry](https://user-images.githubusercontent.com/12365416/112787110-d06e2080-9025-11eb-8118-20c47befcd80.png)

### Case 2: **CONTROLDEP_BR**

**Description:**

Connects the control dependence block's terminator to the instructions in the control dependent block.

---

**Edge type**: CONTROLDEP_BR

**From node**: Inst_Br, **IR Instruction:** \<Branch Instruction\>,  **IR line number**: \<Branch Instruction LN\>, **Source line number**: \<Statement LN\>

**To node**: INST_\<Kind\>, **IR Instruction**: \<Instruction\>,  **IR line number**: \<Instruction LN\>, **Source line number**: \<Statement LN\>

---
**From node**: INST, **IR Instruction:** br i1 %cmp, label %for.body, label %for.end, !dbg !78,  **IR line number**: 108, **Source line number**: 24

**To node**: INST, **IR Instruction**: %6 = load i8*, i8** @key, align 8, !dbg !81,  **IR line number**: 117, **Source line number**: 25

**Example**

![control_dep_br](https://user-images.githubusercontent.com/12365416/112787265-2b077c80-9026-11eb-8184-ca378e685178.png)

### Case 3: CONTROLDEP_IND_BR

** Example ** 

```c
int main()
{
	int x = 1;
	void *jumpTbl[2] =
    { &&RETURN1, &&RETURN2 };

	goto *jumpTbl[x];
RETURN1:
	return 1;
RETURN2:
	return 2;
}
```

---

**Edge type**: CONTROLDEP_INDBR

**From node**: Inst_IndBr, **IR Instruction:** \<Indirect Branch Instruction\>,  **IR line number**: \<Indirect  Branch Instruction LN\>, **Source line number**: \<Statement LN\>

**To node**: INST_\<Kind\>, **IR Instruction**: \<Instruction\>,  **IR line number**: \<Instruction LN\>, **Source line number**: \<Statement LN\>

### Case 4: **CONTROLDEP_CALLINV**

**Description**:

CONTROLDEP_CALLINV edge connects a call site with the function entry point of callee. It indicates the control flow transition from the caller to callee. 

---

**Edge type**: CONTROLDEP_CALLINV 

**From node**: Inst_FunCall, **IR Instruction:** \<Call Instruction\>,  **IR line number**: \<Call Instruction LN\>, **Source line number**: \<Statement LN\>

**From node**: FunctionEntry, **IR Instruction:** \<Function Declaration\>,  **IR line number**: \<Function Label LN\>, **Source line number**: \<Function Definition LN\>

---

**From node**: CALL, **IR Instruction:** %call12 = call i32 @encrypt(i8* %arraydecay8, i32 %conv11), !dbg !124,  **IR line number**: 177, **Source line number**: 39

**To node**: FUNC_ENTRY, **IR Instruction**:  N/A,  **IR line number**: N/A, **Source line number**: N/A

**Example**

In the example program, the main function calls the encrypt function. 

![control_dep_call_inv](https://user-images.githubusercontent.com/12365416/112787151-eda2ef00-9025-11eb-90ae-a1470050f4ee.png)

### Case 5: **CONTROLDEP_CALLRET**

**Description**:

The return instruction in the **initkey** function is connected with the call site of **initkey** in the **main** function.

---

**Edge type**: CONTROLDEP_CALLRET

**From node**: INST, **IR Instruction:** ret i32 %12, !dbg !92,  **IR line number**: 140, **Source line number**: 26

**To node**: CALL, **IR Instruction**: %call12 = call i32 @encrypt(i8* %arraydecay8, i32 %conv11), !dbg !124,  **IR line number**: 177, **Source line number**: 39

![control_call_ret](https://user-images.githubusercontent.com/12365416/112783009-51281f00-901c-11eb-803f-e2938180019b.png)

### Case 6: CONTROLDEP_SWITCH

** Example ** 

```c
int main()
{
	int x;
        ...
	switch(x)
        ...
}
```

### DATA_RET

**Description**:

DATA_RET edge connects the return value to the call instruction in the caller function.  It indicates the data flow from the return instruction to the call instruction.

---

**Line**: Red dash line with label {D_RET}.

**Edge type**: D_RET

**From node**: INST, **IR Instruction:** %12 = load i32, i32* %sz.addr, align 4 ****,  **IR line number**: 139, **Source line number**: 26

**To node**: CALL, **IR Instruction**: %call14 = call i32 @encrypt(i8* %arraydecay10, i32 %conv13),  **IR line number**: 177, **Source line number**: 39

Example

![data_ret](https://user-images.githubusercontent.com/12365416/112787234-17f4ac80-9026-11eb-92bb-d887cd4a84f9.png)

### DATA_DEF_USE

**Description**:

DATA_DEF_USE edge connects two nodes with def and use. It is directly computed from the LLVM def-use chain. 

---

**Line**: Black dotted line with label {D_DEF_USE}.

**Edge type**: D_DEF_USE

**From node**: INST, **IR Instruction:** %0 = load i32, i32* @i, align 4, !dbg !130,  **IR line number**: 184, **Source line number**: 41

**To node**: INST, **IR Instruction**: %conv16 = zext i32 %0 to i64, !dbg !130,  **IR line number**: 185, **Source line number**: 41

**Example**

![data_def_use](https://user-images.githubusercontent.com/12365416/112787927-b2a1bb00-9027-11eb-8252-11599c5f8a32.png)


### DATA_RAW

**Description**:

DATA_RAW connects two nodes with read-after-write dependence. This is flow-sensitive. We use memory dependency LLVM pass to compute this information.

---

**Line**: Black dotted line with label {D_RAW}.

**Edge type**: D_RAW

**From node**: INST, **IR Instruction:** store i32 %sz, i32* %sz.addr, align 4,  **IR line number**: 95, **Source line number**: 23

**To node**: INST, **IR Instruction**: %0 = load i32, i32* %sz.addr, align 4, !dbg !68,  **IR line number**: 97, **Source line number**: 23

**Example**

The load instruction reads from the address which is written by the store instruction. 

![data_raw](https://user-images.githubusercontent.com/12365416/112787693-15df1d80-9027-11eb-8223-1691e2268002.png)


### DATA_ALIAS

**Description**:

DATA_ALIAS edge connects two nodes that have may_alias relations. Note that if two nodes n1 and n2 have may_alias relation, then there are two DATA_ALIAS edges exist between them, one from n1 to n2 and one from n2 to n1. This is because the alias relation is undirectional.

---

**Line**: Black dotted line with label {D_ALIAS}.

**Edge type**: D_ALIAS

**From node**: INST, **IR Instruction:** %0 = load i8*, i8** %str.addr, align 8, !dbg !30,  **IR line number**: 33, **Source line number**: 10

**To node**: INST, **IR Instruction**: %1 = load i8*, i8** %p, align 8, !dbg !31 ,  **IR line number**: 35, **Source line number**: 10

**Example**

In the greeter function, we a local variable **char* p** is defined and it's an alias to the **str** argument. The value of p is stored in %1 register and the argument str is stored in the register %0. Thus, there is an alias edge from %0 and %1, and an alias edge from %1 to %0. 

![data_alias](https://user-images.githubusercontent.com/12365416/112787334-47a3b480-9026-11eb-9a9a-a935e1470839.png)

## Parameter Trees

In the **main** function, there is a call to the **encrypt** function, which takes a **char*** as the first argument. The parameter trees for the char* argument are consists of two nodes: the root node represents the char* parameter and the char child node represent the pointed char.

### PARAMETER_IN

**Description**:

PARAMETER_IN edge represents interprocedural data flow from caller to callee. It connects 

1. actual_parameter_in_tree node and formal_in tree nodes

2. formal_in_tree node and the IR variables that corresponds to this formal_in_tree nodes in the callee. 

**Line**: Blue dash line with label {P_IN}.

**Node Definition**:

**Src**: Actual in tree node / Formal in tree node 

**Dst**: Formal in tree node / INST

**Example**

Start with the call to **encrypt** function, the %arraydecay10 is passed as an argument to the call. Thus, there is a parameter in edge, from the %arraydecay10 to the actual_in node **ACTUAL_IN | 0 | u8***. Then, the actual in node is linked with the formal in tree node which is defined for the first formal parameter **text**. Next, the value of **text** parameter is stored to a the stack address %plaintext.addr. So, any load from the stack address will return the value of text parameter (in this case, it's the char pointer). In the example, a load instruction **%4 = load i8*, i8** %plaintext.addr, align 8** loads from the stack address. Thus, there is a parameter_in edge from the formal tree node of text to the load instruction.

![parameter_in](https://user-images.githubusercontent.com/12365416/112787579-d284af00-9026-11eb-8833-2ca0ca75969c.png)

### PARAMETER_OUT

**Description**:

PARAMETER_OUT edge represents data flow from callee to caller. It connects

1. arguments modified in callee to formal_out_tree node.

2. formal_out_tree node to actual_out_tree node. 

3. actual_out_tree node to the modified variable in caller.

**Line**:  Blue dash line with label {P_OUT}.

**Node Definition**:

**Src**: INST / FORMAL_OUT / ACTUAL_OUT

**Dst**: INST / FORMAL_OUT / ACTUAL_OUT

**Example**

The relevant nodes are highlighted by red rectangle box. And the flow order is shown on the edges. The %age variable in main is passed to function **greeter** and get modified in the function. Thus, there is an actual out edge that connects the second actual parameter with the %age variable.

![parameter_out](https://user-images.githubusercontent.com/12365416/112787509-aec16900-9026-11eb-98c1-586c0f391cf1.png)


### PARAMETER_FIELD

**Description**:

PARAMETER_FIELD edge connects a parent parameter tree node to a child parameter tree node. 

**Line**:  Blue dash line with label {P_F}.

**Node Definition**:

**Src**: ACTUAL_IN / ACTUAL_OUT / FORMAL_IN / FORMAL_OUT

**Dst**: ACTUAL_IN / ACTUAL_OUT / FORMAL_IN / FORMAL_OUT

**Example**

The actual out tree for the first parameter in the encrypt function. The type of the parameter is char*, thus, there are two nodes represent in the parameter trees: the root node represents the pointer and the child node represents the pointed char.

![parameter_field](https://user-images.githubusercontent.com/12365416/112787471-93565e00-9026-11eb-9a64-2e98fc6b7e4f.png)

---

## Annotations

Annotation Nodes are connected to annotated nodes with ANNO_VAR edge type.

**Line**:  green dash line with label {ANNO_VAR}.

### Local annotation

**Description**:

The annotation node for local variable is stored in the function body. 

---

**Edge type**: ANNO_VAR

**From node**: INST, **IR Instruction:** %text2 = bitcast [1024 x i8]* %text to i8*, !dbg !103,  **IR line number**: 158, **Source line number**: 31

**To node**: INST_ANNO_LOCAL, **IR Instruction**: call void @llvm.var.annotation(i8* %text2, i8* getelementptr inbounds ([10 x i8], [10 x i8]* @.str.2, i32 0, i32 0), i8* getelementptr inbounds ([22 x i8], [22 x i8]* @.str. 3, i32 0, i32 0), i32 31), !dbg !103,  **IR line number**: 159, **Source line number**: 31

**Example**:

![local_anno](https://user-images.githubusercontent.com/12365416/112787414-77eb5300-9026-11eb-9a6a-962a8d48668d.png)

### Global annotation

**Description**:

The annotation node for global variable is stored in the global scope. 

---

**Edge type**: ANNO_VAR

**From node**: GLOBAL_VAL_GLOBAL/GLOBAL_VAR_LOCAL, **IR Instruction:** @key = common global i8* null, align 8, !dbg !0,  **IR line number**: 8, **Source line number**: 5

**To node**: INST_ANNO_GLOBAL, **IR Instruction**: @llvm.global.annotations = appending global [1 x { i8*, i8*, i8*, i32 }] [{ i8*, i8*, i8*, i32 } { i8* bitcast (i8** @key to i8*), i8* getelementptr inbounds ([10 x i8], [10 x i8]* @.str.2, i32 0, i32 0), i8* getelementptr inbounds ([22 x i8], [22 x i8]* @.str. 3, i32 0, i32 0), i32 5 }], section "llvm.metadata",  **IR line number**: 20, **Source line number**: 5

**Example**:

![global_anno](https://user-images.githubusercontent.com/12365416/112787376-5ee2a200-9026-11eb-86fb-fe396f11e7b5.png)


## Change History

| Version | Date      |
|---------|-----------|
| 1.0.0   | 3/26/2021 |


## Pending Requests

| Request                                                                                           | Date      | Description                                                                                               | Status     |   |
|---------------------------------------------------------------------------------------------------|-----------|-----------------------------------------------------------------------------------------------------------|------------|---|
| Define Control Edges                                                                              | 4/5/2021  |
| Define a PDG (a graph with nodes and edges)                                                       | 4/1/2021  | | Resolved |
| Define all nodes                                                                                  | 4/1/2021  | | Resolved |  
| Try Structure the nodes such that node types are disjoint                                         | 4/1/2021  | | Resolved |   
| Add an example for CONTROLDEP_IND_BR                                                              | 3/26/2021 |                                                                                                           | Unresolved |   |
| PDG capture C at the moment. Need more changes on handling C++ in future.                         | 3/17/2021 |                                                                                                           | Unresolved |   |
| In C program, add function pointer (invoke) and indirect branch examples.                         | 3/17/2021 | | Resolved |                                                                                                           | Unresolved |   |
| In C program, add two level pointer example.                                                      | 3/17/2021 |                                                                                                           | Unresolved |   |
| if an attributes can apply to more than one subtypes, make it an attribute of the type (a field). | 3/17/2021 |                                                                                                           | Unresolved |   |
| SUBTYPEs are disjointed; union of SUBTYPES is TYPE.                                               | 3/17/2021 |                                                                                                           | Resolved   |   |
| Use TYPE_SUBTYPE for node and edges.                                                              | 3/17/2021 |                                                                                                           | Resolved   |   |
| create nodes for annotation instruction (must be a sink node).                                    | 3/17/2021 | INST_ANNO_LOCAL  INST_ANNO_GLOBAL                                                                         | Resolved   |   |
| Create edges for ANNO_FUNC and ANNO_VAR.                                                          | 3/17/2021 | ANNO_FUNC: from function entry node to annotation node.  ANNO_VAR: from variable node to annotation node. | Resolved   |   |
| Rename CONTROLDEP Edges                                                                           | 3/17/2021 | CONTROLDEP_CALLINV  CONTROLDEP_CALLRET  CONTROLDEP_ENTRY  CONTROLDEP_BR CONTROLDEP_IND_BR                 | Resolved   |   |
| For unhandled nodes and edges, label them with TYPE_OTHERNODE, TYPE_OTHEREDGE.                    | 3/17/2021 |                                                                                                           | Resolved   |   |
| Add GLOBALVAR_GLOBAL / GLOBALVAR_LOCAL to represent global/static variables                       | 3/17/2021 |                                                                                                           | Resolved   |   |
| Remove "sensitive" info from the annotation node.                                                 | 3/17/2021 |                                                                                                           | Resolved   |   |