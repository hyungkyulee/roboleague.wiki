
git link : 

check the dotnet cli help
```
(albert) ~/_dev/_web/roboticists $ dotnet -h
.NET Core SDK (3.1.101)
Usage: dotnet [runtime-options] [path-to-application] [arguments]
Execute a .NET Core application.
runtime-options:
  --additionalprobingpath <path>   Path containing probing policy and assemblies to probe for.
  --additional-deps <path>         Path to additional deps.json file.
  --fx-version <version>           Version of the installed Shared Framework to use to run the application.
  --roll-forward <setting>         Roll forward to framework version  (LatestPatch, Minor, LatestMinor, Major, LatestMajor, Disable).
path-to-application:
  The path to an application .dll file to execute.
Usage: dotnet [sdk-options] [command] [command-options] [arguments]
Execute a .NET Core SDK command.

sdk-options:
  -d|--diagnostics  Enable diagnostic output.
  -h|--help         Show command line help.
  --info            Display .NET Core information.
  --list-runtimes   Display the installed runtimes.
  --list-sdks       Display the installed SDKs.
  --version         Display .NET Core SDK version in use.

SDK commands:
  add               Add a package or reference to a .NET project.
  build             Build a .NET project.
  build-server      Interact with servers started by a build.
  clean             Clean build outputs of a .NET project.
  help              Show command line help.
  list              List project references of a .NET project.
  msbuild           Run Microsoft Build Engine (MSBuild) commands.
  new               Create a new .NET project or file.
  nuget             Provides additional NuGet commands.
  pack              Create a NuGet package.
  publish           Publish a .NET project for deployment.
  remove            Remove a package or reference from a .NET project.
  restore           Restore dependencies specified in a .NET project.
  run               Build and run a .NET project output.
  sln               Modify Visual Studio solution files.
  store             Store the specified assemblies in the runtime package store.
  test              Run unit tests using the test runner specified in a .NET project.
  tool              Install or manage tools that extend the .NET experience.
  vstest            Run Microsoft Test Engine (VSTest) commands.

Additional commands from bundled tools:
  dev-certs         Create and manage development certificates.
  fsi               Start F# Interactive / execute F# scripts.
  sql-cache         SQL Server cache command-line tools.
  user-secrets      Manage development user secrets.
  watch             Start a file watcher that runs a command when files change.

Run 'dotnet [command] --help' for more information on a command.
```

Set the work forlder and link to git
```
(albert) ~/_dev/_web/roboticists $ ls -al
total 4
drwxr-xr-x   4 albert  staff  128  8 Mar 22:15 ./
drwxr-xr-x   7 albert  staff  224  8 Mar 22:14 ../
drwxr-xr-x  12 albert  staff  384  8 Mar 22:15 .git/
-rw-r--r--   1 albert  staff   66  8 Mar 22:15 README.md
```

create solution
```
(albert) ~/_dev/_web/roboticists $ dotnet new sln
Getting ready...
The template "Solution File" was created successfully.
(albert) ~/_dev/_web/roboticists $ ls -al
total 8
drwxr-xr-x   5 albert  staff  160  9 Mar 12:47 ./
drwxr-xr-x   7 albert  staff  224  8 Mar 22:14 ../
drwxr-xr-x  12 albert  staff  384  8 Mar 22:15 .git/
-rw-r--r--   1 albert  staff   66  8 Mar 22:15 README.md
-rw-r--r--   1 albert  staff  540  9 Mar 12:47 roboticists.sln
```

create an basic class library, named 'Domain', 'Application', Persistence according to the architecture.  
```
(albert) ~/_dev/_web/roboticists $ dotnet new  classlib -n Domain
The template "Class library" was created successfully.

Processing post-creation actions...
Running 'dotnet restore' on Domain/Domain.csproj...
  Restore completed in 1.79 sec for /Users/albert/_dev/_web/roboticists/Domain/Domain.csproj.

Restore succeeded.

(albert) ~/_dev/_web/roboticists $ dotnet new classlib -n Application
The template "Class library" was created successfully.

Processing post-creation actions...
Running 'dotnet restore' on Application/Application.csproj...
  Restore completed in 201.99 ms for /Users/albert/_dev/_web/roboticists/Application/Application.csproj.

Restore succeeded.

(albert) ~/_dev/_web/roboticists $ dotnet new classlib -n Persistence
The template "Class library" was created successfully.

Processing post-creation actions...
Running 'dotnet restore' on Persistence/Persistence.csproj...
  Restore completed in 202.77 ms for /Users/albert/_dev/_web/roboticists/Persistence/Persistence.csproj.

Restore succeeded.
```

create a basic .net webapi, named API
```
(albert) ~/_dev/_web/roboticists $ dotnet new webapi -n API
The template "ASP.NET Core Web API" was created successfully.

Processing post-creation actions...
Running 'dotnet restore' on API/API.csproj...
  Restore completed in 119.13 ms for /Users/albert/_dev/_web/roboticists/API/API.csproj.

Restore succeeded.
```

check the folder hierarchy of the architecture.
```
(albert) ~/_dev/_web/roboticists $ ls -al
total 8
drwxr-xr-x   9 albert  staff  288  9 Mar 13:06 ./
drwxr-xr-x   7 albert  staff  224  8 Mar 22:14 ../
drwxr-xr-x  12 albert  staff  384  8 Mar 22:15 .git/
drwxr-xr-x  11 albert  staff  352  9 Mar 13:06 API/
drwxr-xr-x   5 albert  staff  160  9 Mar 13:05 Application/
drwxr-xr-x   5 albert  staff  160  9 Mar 13:03 Domain/
drwxr-xr-x   5 albert  staff  160  9 Mar 13:05 Persistence/
-rw-r--r--   1 albert  staff   66  8 Mar 22:15 README.md
-rw-r--r--   1 albert  staff  540  9 Mar 12:47 roboticists.sln
(albert) ~/_dev/_web/roboticists $ 
```

link the projects to solution
```
(albert) ~/_dev/_web/roboticists $ dotnet sln list
No projects found in the solution.
(albert) ~/_dev/_web/roboticists $ dotnet sln add Domain/ Application/ Persistence/ API/
Project `Domain/Domain.csproj` added to the solution.
Project `Application/Application.csproj` added to the solution.
Project `Persistence/Persistence.csproj` added to the solution.
Project `API/API.csproj` added to the solution.
(albert) ~/_dev/_web/roboticists $ dotnet sln list
Project(s)
----------
Domain/Domain.csproj
Application/Application.csproj
Persistence/Persistence.csproj
API/API.csproj
(albert) ~/_dev/_web/roboticists $ 
```

each project needs to have a reference to other projects according to a dependency.
```
(albert) ~/_dev/_web/roboticists $ cd Application/
(albert) ~/_dev/_web/roboticists/Application $ dotnet add reference ../Domain/ ../Persistence/
Reference `..\Domain\Domain.csproj` added to the project.
Reference `..\Persistence\Persistence.csproj` added to the project.

(albert) ~/_dev/_web/roboticists $ cd API
(albert) ~/_dev/_web/roboticists/API $ dotnet add reference ../Application/
Reference `..\Application\Application.csproj` added to the project.

(albert) ~/_dev/_web/roboticists $ cd Persistence/
(albert) ~/_dev/_web/roboticists/Persistence $ dotnet add reference ../Domain/
Reference `..\Domain\Domain.csproj` added to the project.
```

