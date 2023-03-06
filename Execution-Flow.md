## User Story

Kanye wants to upload his github project so that it will have corresponding online documentation.

### Success Flow

1. User provides a url to their github repository
2. DotDocs clones the project to a temporary location
3. DotDocs aggregates all `.csproj` files and determines if their are unrelated project structures
4. If unrelated project structures, the user is prompted to choose which structure to document for, otherwise the singularity is selected automatically
5. The root `.csproj` file receives the `msbuild` command with parameters to generate an *ms binlog*
6. Upon build completion, the *binlog* is loaded into DotDocs for inspection
7. Required assemblies are aggregated and loaded into a reflection only context for inspection using microsofts `MetadataLoadContext`
8. DotDocs iterates through each local project assembly's types and records them
9. DotDocs inspects each user defined type and retrieve the supporting type info 