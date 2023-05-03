
### Business Logic

#### Get Many Operations
- `contain` operations use a case-insensitive regex search where there can be any characters before or after the target string.
- Responses will return a maximum of 10 entities.

### Repository Endpoint

- <a href="#getrepos">GetRepositories</a>

<a name="getrepos"></a>
#### GetRepositories(`string?` name)
Retrieves a list of repositories that contain the search string within their name.

### Project Endpoint

- <a href="#getprojs">GetProjects</a>

<a name="getprojs"></a>
#### GetProjects(`string?` name)
Retrieves a list of projects that contain the search string within their name.

### Assembly Endpoint

- <a href="#getasms">GetAssemblies</a>

<a name="getasms"></a>
#### GetAssemblies(`string?` name)
Retrieves a list of assemblies that contain the search string within their name.

### Type Endpoint

- <a href="#gettypes">GetTypes</a>

<a name="gettypes"></a>
#### GetTypes(`string?` name)
Retrieves a list of types that contain the search string within their name.
