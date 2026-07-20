## Aspire

Aspire simplifies distributed application development by allowing polygot project launching and configuration orchestration.  It is primarily a CLI tool to simplify development and has no production runtime.  

The application architecture defines a resource dependency graph specified in an AppHost authored in either **typescript** or **C#** with other languares like **python**, **go** and **java** in preview.  The actual projects (or containers) being orchestrated that are part of the distributed application can be written in almost any language.

Aspire is a fast-inner-loop development tool, and not a production runtime.  In fact the AppHost is not deployed to production at all, and no Aspire runtime or libraries are required in the final production deployment.  There are tools to automatically generate Docker Compose or Kubernetes or Azure + Bicep deployment artifacts to automate deployment, and they are all optional.  But no actual runtime is pushed into production.

## Installation

The Aspire prerequisites are primarily the language framework(s) used to author your AppHost, so **node** or **dotnet**, along with a container technology like Docker Desktop (or equivalent).  Containers are not required by Aspire, however many of the seamless integrations, such as redis, postgres (etc), are delivered via containers, so a technology like Docker Desktop is a recommended prerequisite for most developers.  Visual Studio Code also has a nice Aspire extension that is optional.

The Aspire CLI itself can be installed from many different package managers including **WinGet**, **npn**, **NuGet**, **Homebrew**, etc.  Or alternatively the CLI can be installed via the Visual Studio Code extension, and there is an install script if you want to do it all manually.

The Aspire CLI itself is built using various technologies, but everything is delivered as a natively compiled CLI tool.  Internal parts of the Aspire technology are built using **go** and other parts using **dotnet**, but any dependencies are backed directly into the native Aspire CLI tool, so you do not need to install **dotnet** or **go** if you are not directly using those technologies (they package any dotnet/go dependencies internally).

Full instructions to install can be found at https://aspire.dev

## Architecture



