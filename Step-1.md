## Hello World

For "Hello World" in each environment, we'll create an empty .NET Core console application.  To view the entire completed source from this step, see _link to be inserted once everything is done_.

### Uno

This was created using `dotnet new -t console -l C#`.  While there is a "web" target for C#, it pulls in a lot of files that I'd rather not go through and explain.  We will not be using Entity Framework for anything, and though this application will use some of the Identity features of ASP.NET Core MVC, we will not be using its membership features.  Since all of that is out of scope for this effort, and all of this is in the "web" template, we won't use it.  😃  We'll pull in only the packages we need, and cut down on the noise when correlating among the various solutions.

_TODO: stopped here_