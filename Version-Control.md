DotDocs must be capable of tracking changes in an assembly over time (i.e., through different versions).

After performing some research I found [this](https://faboo.org/2020/03/versioned-model/) by Bert Radke describing how relationships with a `from` and `to` property can be used to version track a node.

> This approach involves separating the *identity* from the *state* as throughout all versions the identity remains constant whereas the state changes.

A Repository node wouldn't have a version control as it should only ever have one value in time (i.g., only one url to the github repo).

A Project node would have a `ProjectNode` and a corresponding `ProjectStateNode` node. Version tracking for projects would be done using the assembly version provided

An Assembly node would have a `AssemblyNode` and a corresponding `AssemblyStateNode`.

<p align="center">
  <img src="https://github.com/Chase-William/.Docs.Core/blob/main/resources/media/Assembly-Version-Tracking-v1.png" style="width: 450px;margin-left: auto;margin-right: auto;">
</p>

<p align="center">
  <img src="https://github.com/Chase-William/.Docs.Core/blob/main/resources/media/Assembly-Version-Tracking-v2.png" style="width: 450px;margin-left: auto;margin-right: auto;">
</p>

For example, I can use this approach by creating a `TypeNode` that holds identity and a accompanying `TypeStateNode` tracking the state. A drawback of this approach is that each relationship needs to track state

#### What if a single assembly in a chain of related projects/assemblies is updated to a new version?


