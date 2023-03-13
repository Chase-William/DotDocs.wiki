# What is DotDocs
DotDocs is an online documentation registry for C# packages.

## How to Use

1. First you provide a *url* to your github repository
2. Then authenticate you are the owner

That's it, soon your repository will be available for reading by the public.

## DotDocs.Core Project



### Repository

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
