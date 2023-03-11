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
| Member | ? |
| Comment | ? |

```mermaid
graph LR
    Repository -->|HAS| PA(ProjectA)
    Repository -->|HAS| PB(ProjectB)
    Repository -->|HAS| PC(ProjectC)
    PA -->|PROVIDES| AA(AssemblyA)
    PB -->|PROVIDES| AB(AssemblyB)
    PC -->|PROVIDES| AC(AssemblyC)
    AA -->|HAS| TA(TypeA)
    AA -->|HAS| TB(TypeB)
    AB -->|HAS| T
```

# Node Definitions

## `Repository` Node

### Properties

| Name | Type | Value |
| --- | --- | --- |
| id | `int` | Primary Key of node. |
| name | `string` | Name of the repository. |
| url | `string` | Downloadable location of the repository. |
| commit | `string` | Commit hash of repository that was provided. |
| added | `DateTime` | Datetime of this repository's addition to the database. |

### Relationships

| Key | Value |
| --- | --- |
| 

### Why Type Members are Nodes

`Type` members are nodes because, members need to have their own relationships separate from their declaring type.

### Resources
- [Neo4j Graph Guidelines](https://neo4j.com/docs/getting-started/current/data-modeling/guide-data-modeling/)
- [Neo4j Database Concepts](https://neo4j.com/docs/getting-started/current/appendix/graphdb-concepts/)

> Although you must store a relationship in a particular direction, Neo4j has equal traversal performance in either direction, so you can query the relationship without specifying direction. - [Neo4j Graph Guidelines](https://neo4j.com/docs/getting-started/current/data-modeling/guide-data-modeling/)