This page describes how CRUD *(i.e., Create, Read, Update, Delete)* operations are to be performed and more.

## Adding a Repository Workflow

The diagram below illustrates possibilities that are likely to occur.

1. A repository have a single root project
2. Projects depending on other projects
3. Assemblies depending on other assemblies
4. Types depending on other types
5. Types referencing their associated comment

```mermaid
graph LR
    Repository -->|HAS| PA(Project)
    PA -->|HAS| PB(Project)
    PA -->|HAS| PC(Project)
    PA -->|PRODUCES| AA(Assembly)
    PB -->|PRODUCES| AB(Assembly)
    PC -->|PRODUCES| AC(Assembly)
    AA -->|USES| AC
    AA -->|HAS| TA(Type)
    AA -->|HAS| TB(Type)
    AB -->|HAS| TC(Type)
    AC -->|HAS| TD(Type)
    AA -->|USES| TD
    AC -->|HAS| TE(Type)
    AC -->|HAS| TF(Type)
    AC -->|USES| AD(Assembly)
    AD -->|HAS| ADTA(Type)
    AD -->|HAS| ADTB(Type)
    AD -->|USES| AE(Assembly)
    AE -->|HAS| AETA(Type)
    AE -->|HAS| AETB(Type)
    AE -->|USES| AF(Assembly)
    AE -->|USES| AG(Assembly)
    AG -->|HAS| AGTA(Type)
    AETA -->|USES| AGTA
    AG -->|HAS| AGTB(Type)
    AG -->|USES| AH(Assembly)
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

The key to inserting such a mess into a database is to perform a version of DFS *(i.e., Depth-First-Search)* with each node type. We start by inserting the nodes with the least *out-going* relationships *(i.e., the deepest level in the tree, also the ones with the most incoming relationships)*. Then, we work our way up one level at a time creating a new node and referencing an existing lower level node. With this approach, we *should* remove the possibility of inserting a node and attempt to establish a relationship with another node that doesn't exist yet. This high level approach applies to `Project`, `Assembly` and `Type` nodes.

### Steps:
1. Insert the `Repository` node
2. Insert `Project` nodes
3. Link `Repository` node to root `Project` node
4. Insert `Assembly` nodes
5. 

#### Insert Type w/ Assembly Relationship

Insert an new `Type` node and create the relationship to it's owning assembly.

```
MATCH
  (a:Assembly)
WHERE a.id = <number>
CREATE (a)-[r:HAS]->(t:Type{name:'MyType'})
RETURN type(r), t
```

#### Insert Node Using Another Node

Insert a new `Type` node and create the dependency relationship.

```
MATCH
  (d:Type)
WHERE d.id = <number>
CREATE (t:Type{name:'MyType'})-[r:USES]->(d)
RETURN type(r), t
```

[Cypher Markdown Docs](https://github.com/adambard/learnxinyminutes-docs/blob/master/cypher.html.markdown)
