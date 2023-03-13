### Questions

#### Separate the User Web Server from the .NET Server responsible for processing repositories.

The process of *documenting* a repository is a long and expensive as downloading, building, and analyzing takes considerable time. Would it be best to have separate servers; one for the user website and another for handling these long running task. Therefore, the user website could be a `Node.js` site using `Next.js` and the backing long running task site `ASP.NET`. Bottom line is, I need a program running `.NET 6.0` to perform the actual work and I don't want these long running task to interfere with user experience.

With this approach, we would have 2 RestAPIs, 1 Web Server, and 2 Databases.

## Project Structure

- `DotDocs.Core`, contains business layer logic
- `DotDocs.Models`, contains data layer logic


