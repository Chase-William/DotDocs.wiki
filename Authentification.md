The only way to prevent individuals other than the repository owner the right of adding a repositories to DotDocs would be through authenticating them through Github.

1. A user attempts to submit a repository to DotDocs to be added to the documentation web
2. DotDocs queries the repository to determine who owns it
3. We need to authenticate...


#### Auth Solution
If we have the owner account email, we could send them a code and have them enter it. I prefer this email approach over logging in as it is much simpler for now.

