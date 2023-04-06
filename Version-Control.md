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

<p align="center">
  <img src="https://github.com/Chase-William/.Docs.Core/blob/main/resources/media/Assembly-Version-Tracking-v3.png" style="width: 450px;margin-left: auto;margin-right: auto;">
</p>

<p align="center">
  <img src="https://github.com/Chase-William/.Docs.Core/blob/main/resources/media/VT-Solution-Rel-Based.png" style="width: 450px;margin-left: auto;margin-right: auto;">
</p>

<p align="center">
  <img src="https://github.com/Chase-William/.Docs.Core/blob/main/resources/media/VT-Solution-Node-Based.png" style="width: 450px;margin-left: auto;margin-right: auto;">
</p>

### Step By Step Addition of Versions

<p align="center">
  <img src="https://github.com/Chase-William/.Docs.Core/blob/main/resources/media/VT-Solution-Node-Based.png" style="width: 450px;margin-left: auto;margin-right: auto;">
</p>

As show above, the addition of other versions into the system results in the neighboring version nodes requiring updates. Specifically, this behavior is similar of that of a `DoublyLinkedList` where each element *points* to the next and previous element. Each `from` property is inclusive meaning that the related state node does define that version. Each `to` property is exclusive meaning it defines up to, but not including it's referenced version.

### Why is `from` Inclusive

Every relationship between a identity node and state node will contain a `from` property which will initially be set to the version used to create that relationship.

#### Why is `to` Exclusive

1. We cannot have two different definitions provided for a single version.
2. The `to` property does not exist on the last node in a sequence.

#### Interval Notation of Versions

```
Node Id:2 = [1.0.0, 1.0.5)
Node Id:4 = [1.0.5, 1.1.3)
Node Id:3 = [1.1.3]
```

But what if:

```
Node Id:2 = [1.0.0, 1.0.5)
Node Id:4 = [1.0.5, 1.1.0) <-- Here 1.1.3 to 1.1.0
Node Id:3 = [1.1.3]
```

In this modified instance of the above example, we have changed node id:4 to have a `to` value of *1.1.0* instead of *1.1.3*, therefore, there is a gap in the version timeline between node id:4 and id:3. The system will be designed to stretch from a *from* version to that of the next *from* version to prevent this gap. Adding versions later that fall within a stretched region will use value comparisons to determine if the current definition accurately describes the incoming definition. If it does, continue using the existing definition and add the incoming version to a list of already checked versions (i.e., this could be used to prevent redundant comparisons if my system was different).


