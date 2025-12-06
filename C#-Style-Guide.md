# Style Guide

We use `dotnet format` to format our code. It's recommended you run this on each pull request.

For general guidance on C# style, refer to Microsoft's [C# Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) doc.

Also, when in doubt, just be consistent within the current file. So you can often use existing code as a guide for how to structure your code.

## Coding Tips

- For value types with no logic in them, read-only fields are best. For complex classes where there are methods, getters, and properties prefer usage of properties. When in doubt, just be consistent within the given file.
- Avoid `var` in most cases. Prefer being explicit in your code (reading code happens more often than writing code).
- Handle all `null` values. You should very rarely (if ever) use the `!` operator, as its often hard to guarantee that a nullable value never returns null at run time. Prefer adding a null check instead.
- Avoid `Single`/`SingleOrDefault`. This will throw an exception if the data returns multiple values for any reason. It's often difficult to guarantee this. Instead consider `First`/`FirstOrDefault` if you only care about one result. Alternatively you could just allow the query to return a List of results and inspect the count. If it's larger than what you expected (e.g. larger than 1), gracefully handle the issue (log an error, return early, use a default value, whatever).

## Contributor Guidelines

- We use a global `Using.cs` file so that we don't need to specify common `using` directives at the top of each file. For more details, see this [blog post](https://devtechblogs.com/posts/Global-Using-In-CSharp10/)
- Avoid code that can throw an exception. Please handle all exceptions gracefully
- Do not submit code with any warnings. Please resolve all warnings appropriately
- All PRs should be accompanied by unit tests
