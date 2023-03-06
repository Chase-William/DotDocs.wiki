## Data Storage Overview

### Why

We want to store project type & member information so that webpages can be generated from queried information. This *queried information* is provided by the user when they initially added their project via submitting their github project url.

### Why `neo4j`, a *Graph Database*

Due to the nature of type systems, a graph database would be the best option for representation. From my research online, `neo4j` is a *rather large* solution, being called a *800lbs gorilla* by an instructor at RIT, but it overs a lot of community support. This includes tools to assist with learning how to use the damn thing which is paramount considering graph databases are new to me.

### Handling Project Instances

#### What do We Want?



#### Assumptions

When a user request documentation for a project, we assume all locally defined projects referenced are to be apart of *this* project and version.

**What local projects referenced that are actually git sub-modules?**

### Handling Version Tracking



