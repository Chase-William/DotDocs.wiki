# Important Guidelines
- [Neo4j Naming Conventions](https://neo4j.com/docs/getting-started/current/appendix/graphdb-concepts/#graphdb-naming-conventions)
- [Supported Types](https://neo4j.com/docs/cypher-manual/current/syntax/values/#_property_type_details)

## DotDocs Graph Taxonomy

| Node | Description |
| --- | --- |
| Repository | Refers to a repository that was used; the true origin of all data in the database. |
| Project | Refers to a C# project (i.e., `.csproj`) that came from a repository. |
| Assembly | Refers to a C# assembly (i.e., `.dll`) that was either built from a `Project` or provided as a supporting assembly. |
| Type | Refers to a C# type defined within an assembly. |
| Property | Refers to a C# property residing within a C# type. |
| Event | Refers to a C# event residing within a C# type. |
| Method | Refers to a C# method residing within a C# type. |
| Field | Refers to a C# field residing within a C# type. |
| CommonComment | Refers to a comment denoting a C# field, property, or event. |
| TypeComment | Refers to a comment denoting a C# type. |
| MethodComment | Refers to a comment denoting a C# method. |

```mermaid
graph LR
    Repository -->|HAS| PA(Project)
    Repository -->|HAS| PB(Project)
    Repository -->|HAS| PC(Project)
    PA -->|PRODUCES| AA(Assembly)
    PB -->|PRODUCES| AB(Assembly)
    PC -->|PRODUCES| AC(Assembly)
    AA -->|HAS| TA(Type)
    AA -->|HAS| TB(Type)
    AB -->|HAS| TC(Type)
    AC -->|HAS| TD(Type)
    AC -->|HAS| TE(Type)
    AC -->|HAS| TF(Type)
    AC -->|USES| AD(Assembly)
    AD -->|HAS| TG(Type)
    TG -->|HAS| TCG(TypeComment)
    TF -->|HAS| TCF(TypeComment)
    TA -->|HAS| TCA(TypeComment)
    TD -->|HAS| TCD(TypeComment)
    TE -->|USES| TF
    TF -->|HAS| EA(Event)
    TF -->|HAS| PROPA(Property)
    EA -->|HAS| CCA(CommonComment)
    PROPA -->|HAS| CCB(CommentComment)
    TD -->|HAS| MA(Method)
    MA -->|HAS| MCA(MethodComment)
    TE -->|HAS| FA(Field)
```

# Node Definitions

## `Repository` Node

Represents a github repository that has C# projects.

### Properties

| Name | Type | Description |
| --- | --- | --- |
| id | `int` | Primary Key of node. |
| name | `string` | Name of the repository. |
| url | `string` | Downloadable location of the repository. |
| commit | `string` | Commit hash of repository that was provided. |
| added | `DateTime` | Datetime of this repository's addition to the database. |

### Relationships

| Name | Target | Description |
| --- | --- | --- |
| HAS | `Project` | Denotes the referenced project is apart of this repository. |

```mermaid
graph LR
    Repository -->|HAS| PA(ProjectA)
    Repository -->|HAS| PB(ProjectB)
```

## `Project` Node

Represents a C# project that produces an assembly.

### Properties

| Name | Type | Description |
| --- | --- | --- |
| id | `int` | Primary Key. |
| name | `string` | Name of this project. |
| sdk | `string` | Software Developer Kit this project uses. |
| targetFramework | `string` | Target Framework of this project. |

### Relationships

| Name | Target | Description |
| --- | --- | --- |
| USES | `Project` | Denotes the *sender* project depends on and uses the *target* project. |
| PRODUCES | `Assembly` | Denotes the *sender* project, once compiled, produces the *target* assembly. |

```mermaid
graph LR
    PA(ProjectA) -->|USES| PB(ProjectB)
    PA -->|PRODUCES| AA(AssemblyA)
    PB -->|PRODUCES| AB(AssemblyB)
```

## `Assembly` Node

Represents a C# assembly (i.e., `.dll`) that may be produced by a `Project` or simply exists as a supporting library.

### Properties

| Name | Type | Description |
| --- | --- | --- |
| id | `int` | Primary Key. |
| name | `string` | Name of the assembly. |

### Relationships

| Name | Target | Description |
| --- | --- | --- |
| USES | `Project` | Denotes the *sender* project depends on and uses the *target* project. |

```mermaid
graph LR
    AA(AssemblyA) -->|USES| AB(AssemblyB)
    AA -->|USES| AC(AssemblyC)
    AC -->|USES| AD(AssemblyD)
```

> The above figure is basically a conventional assembly dependency graph.

## `Type` Node

Represents a C# `Type` that belongs to an assembly.

> The properties below are actually pulled from a `TypeInfo` instance providing more detail than the `Type` type.

### Properties

| Name | Type | Description |
| --- | --- | --- |
| id | `int` | Primary Key. | 
| assemblyQualifiedName | `string` | [Read](#typeInfo) |
| containsGenericParameters | `boolean` | [Read](#typeInfo) |
| fullName | `string` | [Read](#typeInfo) |
| genericParameterPosition | `int` | [Read](#typeInfo) |
| hasElementType | `boolean` | [Read](#typeInfo) |
| isAbstract | `boolean` | [Read](#typeInfo) |
| isAnsiClass | `boolean` | [Read](#typeInfo) |
| isArray | `boolean` | [Read](#typeInfo) |
| isAutoClass | `boolean` | [Read](#typeInfo) |
| isAutoLayout | `boolean` | [Read](#typeInfo) |
| isByRef | `boolean` | [Read](#typeInfo) |
| isByRefLike | `boolean` | [Read](#typeInfo) |
| isClass | `boolean` | [Read](#typeInfo) |
| isCOMObject | `boolean` | [Read](#typeInfo) |
| isConstructedGenericType | `boolean` | [Read](#typeInfo) |
| isContextful | `boolean` | [Read](#typeInfo) |
| isEnum | `boolean` | [Read](#typeInfo) |
| isExplicitLayout | `boolean` | [Read](#typeInfo) |
| isGenericMethodParameter | `boolean` | [Read](#typeInfo) |
| isGenericParameter | `boolean` | [Read](#typeInfo) |
| isGenericType | `boolean` | [Read](#typeInfo) |
| isGenericTypeDefinition | `boolean` | [Read](#typeInfo) |
| isGenericTypeParameter | `boolean` | [Read](#typeInfo) |
| isInterface | `boolean` | [Read](#typeInfo) |
| isLayoutSequential | `boolean` | [Read](#typeInfo) |
| isMarshalByRef | `boolean` | [Read](#typeInfo) |
| isNested | `boolean` | [Read](#typeInfo) |
| isNestedAssembly | `boolean` | [Read](#typeInfo) |
| isNestedFamANDAssem | `boolean` | [Read](#typeInfo) |
| isNestedFamily | `boolean` | [Read](#typeInfo) |
| isNestedFamORAssem | `boolean` | [Read](#typeInfo) |
| isNestedPrivate | `boolean` | [Read](#typeInfo) |
| isNestedPublic | `boolean` | [Read](#typeInfo) |
| isPublic | `boolean` | [Read](#typeInfo) |
| isSealed | `boolean` | [Read](#typeInfo) |
| isSerializable | `boolean` | [Read](#typeInfo) |
| isSignatureType | `boolean` | [Read](#typeInfo) |
| isSZArray | `boolean` | [Read](#typeInfo) |
| isTypeDefinition | `boolean` | [Read](#typeInfo) |
| isUnicodeClass | `boolean` | [Read](#typeInfo) |
| isValueType | `boolean` | [Read](#typeInfo) |
| isVariableBoundArray | `boolean` | [Read](#typeInfo) |
| isVisible | `boolean` | [Read](#typeInfo) |
| isSpecialName | `boolean` | [Read](#typeInfo) |
| name | `string` | [Read](#typeInfo) |
| namespace | `string` | [Read](#typeInfo) |

### Non-Stored Computed Model Properties

| Name | Description |
| --- | --- |
| isStatic | Determined by, `Type.IsAbstract && Type.IsSealed`. |
| isPrivate | Determined by, `Type.IsNestedPrivate`. |
| isProtected | Determined by, `Type.IsNestedFamily \|\| Type.IsNestedFamANDAssem \|\| Type.IsNestedFamORAssem`. |
| isInternal | Determined by, `info.IsNotPublic && !info.IsNested \|\| info.IsNestedAssembly \|\| info.IsNestedFamORAssem \|\| info.IsNestedFamANDAssem`. |

### Relationships

| Name | Target | Description |
| --- | --- | --- |
| USES | `Type` | Denotes the *sender* type is dependent on the *target* type. |
| HAS | `TypeComment` | Denotes this type has a comment. **Subject to change when versioning is implemented.** |

#### *USES* Relationship

| Properties | Type | Value(s) | Description |
| --- | --- | --- | --- |
| context | `string` | baseType, declaringType, underlyingSystemType | Denotes the context (i.e., property) the relationship exists for. |

> The `Type` node uses relationships instead of properties when referencing other `Type` nodes explaining the quantity relationship definitions. For example, for the property [BaseType](https://learn.microsoft.com/en-us/dotnet/api/system.type.basetype), we use a relationship instead of a foreign key.

## Comment Nodes

The following nodes represent comments given to various C# assembly members and/or type members.

Comments do not create their own relationships, as they have an Out-Degree *(outdeg(v))* of 0. In other words, they only receive existing relationships.

### `CommonComment` Node

Represents a comment denoting a C# field, property, or event.

#### Properties

| Name | Type | Description |
| --- | --- | --- |
| id | `int` | Primary Key. | 
| summary | `string` | Summary of the comment. |
| example | `string` | Example of the comment. |
| remarks | `string` | Remarks about the comment. |

### `TypeComment` Node

Represents a comment denoting a C# type.

#### Properties

| Name | Type | Description |
| --- | --- | --- |
| id | `int` | Primary Key. | 
| summary | `string` | Summary of the comment. |
| example | `string` | Example of the comment. |
| remarks | `string` | Remarks about the comment. |
| parameters | `List<string name, string text>` | Descriptions of delegate type parameters. |

### `MethodComment` Node

Represents a comment denoting a C# method.

#### Properties

| Name | Type | Description |
| --- | --- | --- |
| id | `int` | Primary Key. | 
| summary | `string` | Summary of the comment. |
| example | `string` | Example of the comment. |
| remarks | `string` | Remarks about the comment. |
| parameters | `List<string name, string text>` | Descriptions of method parameters. |
| typeParameters | `List<string name, string text>` | Descriptions of a methods type parameters. |
| responses | `List<string code, string text>` | Descriptions of codes. |
| returns | `string` | Text regarding the method's return. |

## Member Nodes

The following nodes represent members that can exist within a C# type.

### `Event` Node

#### Properties

| Name | Type | Description |
| --- | --- | --- |
| id | `int` | Primary Key. |
| name | `string` | Name of the assembly. |

#### Relationships

### `Field` Node

Represents a C# field that resides within a C# type.

#### Properties

| Name | Type | Description |
| --- | --- | --- |
| id | `int` | Primary Key. |
| isAssembly | `boolean` | [Read](#typeInfo) |
| isFamily | `boolean` | [Read](#typeInfo) |
| isFamilyAndAssembly | `boolean` | [Read](#typeInfo) |
| isFamilyOrAssembly | `boolean` | [Read](#typeInfo) |
| isInitOnly | `boolean` | [Read](#typeInfo) |
| isLiteral | `boolean` | [Read](#typeInfo) |
| isNotSerialized | `boolean` | [Read](#typeInfo) |
| isPinvokeImpl | `boolean` | [Read](#typeInfo) |
| isPrivate | `boolean` | [Read](#typeInfo) |
| isPublic | `boolean` | [Read](#typeInfo) |
| isSecurityCritical | `boolean` | [Read](#typeInfo) |
| isSecuritySafeCritical | `boolean` | [Read](#typeInfo) |
| isSecurityTransparent | `boolean` | [Read](#typeInfo) |
| isSpecialName | `boolean` | [Read](#typeInfo) |
| isStatic | `boolean` | [Read](#typeInfo) |
| name | `string` | [Read](#typeInfo) |

#### Relationships

| Name | Target | Description |
| --- | --- | --- |
| USES | `Type` | Denotes the *sender* type is dependent on the *target* type. |

##### *USES* Relationship

| Properties | Type | Value(s) | Description |
| --- | --- | --- | --- |
| context | `string` | fieldType, declaringType, [Read](#typeInfo) | Denotes the context (i.e., property) the relationship exist for. |

### `Method` Node

#### Properties

| Name | Type | Description |
| --- | --- | --- |
| id | `int` | Primary Key. |
| containsGenericParameters | `boolean` | [Read](#typeInfo) |
| isAbstract | `boolean` | [Read](#typeInfo) |
| isAssembly | `boolean` | [Read](#typeInfo) |
| isConstructedGenericMethod | `boolean` | [Read](#typeInfo) |
| isConstructor | `boolean` | [Read](#typeInfo) |
| isFamily | `boolean` | [Read](#typeInfo) |
| isFamilyAndAssembly | `boolean` | [Read](#typeInfo) |
| isFamilyOrAssembly | `boolean` | [Read](#typeInfo) |
| isFinal | `boolean` | [Read](#typeInfo) |
| isGenericMethod | `boolean` | [Read](#typeInfo) |
| isGenericMethodDefinition | `boolean` | [Read](#typeInfo) |
| isHideBySig | `boolean` | [Read](#typeInfo) |
| isPrivate | `boolean` | [Read](#typeInfo) |
| isPublic | `boolean` | [Read](#typeInfo) |
| isSpecialName | `boolean` | [Read](#typeInfo) |
| isStatic | `boolean` | [Read](#typeInfo) |
| isVirtual | `boolean` | [Read](#typeInfo) |
| name | `string` | [Read](#typeInfo) |

#### Relationships


### `Property` Node


### Why Type Members are Nodes

`Type` members are nodes because, members need to have their own relationships separate from their declaring type.

### Resources
- [Neo4j Graph Guidelines](https://neo4j.com/docs/getting-started/current/data-modeling/guide-data-modeling/)
- [Neo4j Database Concepts](https://neo4j.com/docs/getting-started/current/appendix/graphdb-concepts/)
- [Graph Terminology](https://www.csl.mtu.edu/cs2321/www/newLectures/24_Graph_Terminology.html)

> Although you must store a relationship in a particular direction, Neo4j has equal traversal performance in either direction, so you can query the relationship without specifying direction. - [Neo4j Graph Guidelines](https://neo4j.com/docs/getting-started/current/data-modeling/guide-data-modeling/)

<a name="typeInfo"></a>
#### [`TypeInfo`](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.typeinfo)
#### [`FieldInfo`](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.fieldinfo)
#### [`MethodInfo`](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo)