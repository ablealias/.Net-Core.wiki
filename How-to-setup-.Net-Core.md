Install .Net Core SDK from [.Net Core Download](https://www.microsoft.com/net/download/windows)

How to check .Net installed or not and where it is installed and installed version?
go to commandline 

`C:\>where dotnet` (this will show the path of dotnet installed)

`C:\> dotnet --version` (this will show installed version)

To create a new project 

`C:\YourFolder>dotnet new web -o ProjectName`

**Web** is a template name in dotnet core framework, you could see many templates by giving the commandline code 
`dotnet new --help`

**-o** will create a **new project folder** depends on the name given after -o

**List of templates**

![](https://github.com/ablealias/.Net-Core/blob/master/Core_Templates.PNG)

To open the project in VisualStudio Code, enter below code in Command line from project folder

`C:\YourFolder\ProjectFolder>code .`

To build a project in Code, open the Terminal (Ctrl+~), Select the Powershell and type below command

`C:\YourFolder\ProjectFolder>dotnet build`

![](https://github.com/ablealias/.Net-Core/blob/master/terminal.PNG)

To run the project, type the command `dotnet run`, for example

![](https://github.com/ablealias/.Net-Core/blob/master/dotnet_run.PNG)