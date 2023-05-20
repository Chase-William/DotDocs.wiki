My second attempt at designing a better version tracking system.

I found my previous design was too complicated and therefore error prone as well as having critical issues. For example, how do I easily show a type was removed in a particular version? A special key word? There must a better approach... Hence:

![graph](https://github.com/Chase-William/DotDocs/assets/46757278/6414f841-9c77-4742-aff0-6462ced54ef6)

In the diagram above we can see two identity nodes, node `i0` and `i1` each referencing their own state nodes. However, notice how `s6` state node 6 depends `s1` state node 1. This means the same node in two other versions `s5` and `s4` do not have a dependency on `s1`, however, it does in the version `s6` was released in.

## Generic Rules

- **State nodes only depend on other state nodes.** 
  - Depending on an identity node is not allowed as that suggest the relationship is constant throughout versions.
- **Each state node has a property containing versions.** 
  - Each state may be identical in multiple versions, therefore, an array is used.
  - Relationships do not contain version info so the state node may act as a single source of truth.
  - It will become ambiguous which version a state node depends on of another state node when the other has identical states throughout multiple versions. (*Basically referencing an array of valid values*) 
**See Diagram Below**
![graph](https://github.com/Chase-William/DotDocs/assets/46757278/336a8f15-1ae0-425c-a859-7b0ae926d762)
- **It should be impossible for `s4` to depend on `s3` as the relationship between `s2` and `s5` proves `s4` existed before `s3`.**
  - This can be deferred as the version and it's dependencies are inserted holistically or not at all at one given time. There are not partial inserts where later updates are required.
- **Identity nodes only contain immutable data.**
  - The contents of an identity node are to never change, any mutable content should find itself residing in a state node instead.
- **The absence of a state node in a particular version means it was deleted in that release.** *(when viewing a version that was successfully inserted)*
  - Absence, depending on context can also mean the version was never added to the graph.
- **A state node should never reference another state node that does not already exist.**
  - Dependencies should be inserted before dependents.