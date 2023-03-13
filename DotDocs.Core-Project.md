Welcome, this page contains documentation regarding the `DotDocs.Core` project implementation details.

| Type Name | Description |
| --- | --- |
| `Repository` | Used to manage a repository that must be downloaded then processed. |
| `ProjectDocument` | Used to manage a `.csproj` file and store relationship data to other project files. |

## Types

### `Repository`

#### Methods

##### `public` `Repository` Download()

Responsible for cloning a repository to disk.

1. Creates a directory to save the downloaded repository if needed.
2. Uses `git` and `PowerShell` to perform a *git clone <url>* to the download location.
3. Validate the download location is no longer empty.  **TODO**

##### `public` `Repository` GetCommitInfo()

Responsible for getting the commit SHA of the repository and setting the *Commit* property.

1. Locate the *HEAD* file in the *.git/* directory
  - Throw a `FileNotFoundException` if target doesn't exist
2. Read in the *HEAD* file to determine where to find the commit hash
3. Sanitize the text read from the *HEAD* file so it can become a usable path
  - Throw a `FileNotFoundException` if new target doesn't exist
4. Read in the target *(i.g., .git/refs/head/main)*
5. Sanitize the text read
6. Set the *Commit* property

Here is a concise example of the two areas of interest on disk:

```
.git/HEAD // This provides the path below...
.git/refs/head/main // This is a popular location for the head commit
```

The `return` of this method is for method chaining.

##### `public` `Repository` MakeProjectGraph()

Responsible for creating dependency graphs containing `.csproj` projects only. Each project behaves like a node where it references it's dependencies.

1. Compile an array of all `.csproj` file locations in the repository
2. Validate at least one `.csproj` file was found **TODO**
3. Call `FindRootProjects(...)` passing in the project files found earlier
4. Set the *ProjectGraphs* property to the results from `FindRootProject(...)

The `return` of this method is for method chaining.

##### `static` `IEnumerable<ProjectDocument>` FindRootProject(`List<string>` projectFiles)

Responsible for creating dependency trees of type `ProjectDocument` for each respective project file.

```mermaid
graph LR
    PA(Project *root*) --> PB(Project)
    PA --> PC(Project)
    PC --> PD(Project)
    PE(Project *root*) --> PF(Project)
```

> The above diagram illustrates a possible situation where there are two separate project trees in the repository. In this case, the user will be asked to choose which to document. However, if only one root project exists, documentation would proceed automatically.

The `return` of this method will be a list of root nodes.

##### `public` `Repository` SetActiveProject()

Responsible for prompting the user **in the console application (subject to change)** if multiple root project were found. If only one root project was found, the *ActiveProject* property is set automatically.

The `return` of this method is for method chaining.

##### `public` `Repository` EnableDocumentationGeneration()

Responsible for recursively enabling documentation generation in all `.csproj` files in the tree present in the *ActivePRoject* property.

> This method delegates calls to other functions residing in the `ProjectDocument` type that perform IO operations, therefore, `IOExceptions` are plausible.

The `return` of this method is for method chaining.

##### `public` `Repository` Build()

Responsible for initiating the build process for the active project tree.

The `return` of this method is for method chaining.

##### `public` `Repository` Prepare()

Responsible for performing any changes required after building but before documenting.

The `return` of this method is for method chaining.

##### `public` `Repository` Document()

Responsible for finally *documenting* or updating the database to include new information.

The `return` of this method is for method chaining.

### `ProjectDocument`

#### Properties

##### `ProjectDocument?` Parent

The parent project document that depends on *this* instance. 

> If null, this project is a root project.

##### `List<ProjectDocument>` Dependencies

The `ProjectDocument`s (i.e., `.csproj` files) this `ProjectDocument` instance depends on.

##### `string` ProjectFilePath

The actual path to the `.csproj` file this `ProjectDocument` manages.

#### Fields

##### `XDocument` xDoc

The `XML` read/write API used to manipulate the `.csproj` file.

#### Methods

##### `public` `void` EnableDocumentationGenerate(`bool` recursive = true)

Responsible for overwriting the referenced `.csproj` file to add the `<GenerateDocumentationFile>True</GenerateDocumentationFile>` flag if needed. If the flag's value is *false*, it is set to *true*.

Parameter *recursive* determines if the *GenerateDocumentationFile* flag should also be set to true for all child `ProjectDocument` instances too recursively.

##### `public` `static` `ProjectDocument` From(`string` projectFile, `List<string>` projectFiles, `List<ProjectDocument>` projects)

Instantiates a new `ProjectDocument` instance for the current specified *projectFile* while ensuring dependency projectFiles are instantiated recursively. 