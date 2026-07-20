## Aspire

Aspire simplifies distributed application development by allowing polyglot project configuration, launching and orchestration.  It is primarily a CLI tool to simplify the development experience and has no production runtime.

The application architecture defines a resource dependency graph specified in an AppHost authored in either **typescript** or **C#** with other languages like **python**, **go** and **java** currently in preview.  The actual projects (or containers) being orchestrated that are part of the distributed application can be written in almost any language.

Aspire is a fast-inner-loop development tool, and not a production runtime.  In fact the AppHost is not usually deployed to production at all, and no Aspire runtime or libraries are required in the final production deployment.  It is still possible to deploy the Aspire dashboard and app host to production if wanted.

There are tools to automatically generate Docker Compose or Kubernetes or Azure + Bicep deployment artifacts to automate deployment, and they are all optional.  No runtime is used in production.  The AppHost itself is not used in production and instead the defined distributed application graph is *optionally* transformed to deployment artifacts.

The key value-adds are:
- Developers can define the distributed application architecture in their preferred AppHost language, allowing a strongly-typed fluent style definition of the distributed application.  
- Ports, URLs and general configuration information can be automatically assigned and propagated via environment variables to the various projects or containers that make up the distributed application.
- Aspire includes a powerful dashboard that operates as an Open Telemetry collector and viewer for consolidated logs, traces, metrics and visualization of the application architecture, along with consolidated environment variable and configuration viewing.
- Projects and container status (health, etc) can be viewed via the dashboard, including stopping or restarting projects or containers (with deep integration with Docker Desktop, etc).  Custom menus can be added to the dashboard via the AppHost (for each resource) enabling common developer experiences like "Populate database with test data" or "Run cleanup", etc.
- Custom integrations provide fluent APIs to easily integrate external services and containers.  Strongly typed fluent methods are dynamically generated and consumed by the AppHost in your language of choice.  Integrations can be added using the CLI tool for example ```aspire add redis```
- AI skills can be automatically installed for the most used Agentic CLI tools like Claude Code, Gemini CLI or Copilot.  Aspire also includes an MCP server allowing Agentic CLI tools to see and control everything inside the Dashboard, including restarting processes and viewing logs, metrics and traces. 

## Installation

The Aspire prerequisites are primarily the language framework(s) used to author your AppHost, so **node** or **dotnet**, along with a container technology like Docker Desktop (or equivalent).  Containers are not required by Aspire, however many of the seamless integrations, such as redis, postgres (etc), are delivered via containers, so a technology like Docker Desktop is a recommended prerequisite for most developers.  Visual Studio Code also has a nice Aspire extension that is optional.

The Aspire CLI itself can be installed from many different package managers including **WinGet**, **npm**, **NuGet**, **Homebrew**, etc.  Or alternatively the CLI can be installed via the Visual Studio Code extension, and there is an install script if you want to do it all manually.

The Aspire CLI itself is built using various technologies, but everything is delivered as a natively compiled CLI tool.  Internal parts of the Aspire technology are built using **go** and other parts using **dotnet**, but any dependencies are baked directly into the native Aspire CLI tool, so you do not need to install **dotnet** or **go** if you are not directly using those technologies (they package any dotnet/go dependencies internally).

Full instructions to install can be found at https://aspire.dev

## Quick start
- ```aspire init``` can be used to configure aspire for the current directory.
- ```aspire agent init``` to configure AI skills (.agents dir) and MCP server
- ```aspire new``` can be used to create a default example template
- ```aspire run``` to start the project
- ```aspire agent mcp``` to start the MCP server
- ```aspire restore``` to manually restore all integrations and regenerate app host fluent client functions.
- ```aspire dashboard run``` to manually start the dashboard in standalone mode.
- ```aspire stop``` to stop aspire.

## Architecture
The Aspire CLI is a native command line tool installed in the ~/.aspire directory and internally packages its own dependencies into the install directory, including the Aspire Dashboard, Aspire AppHost Server, and the DCP orchestration engine.

When you create an Aspire project using ```aspire new``` or ```aspire init``` a project level .aspire directory will also be created containing an auto-generated module that is imported into your app host.  In addition you will find a directory level ```aspire.config.json``` referencing the app host and language (*typescript* or *C#*).  Here is a simple typescript apphost.mts file:
```ts
import { createBuilder } from './.aspire/modules/aspire.mjs';

const builder = await createBuilder();

// Add Express API
const api = await builder
    .addNodeApp("api", "./api", "src/index.ts")
    .withHttpEndpoint({ env: "PORT" });

// Add Vite frontend and reference the API
const frontend = await builder
    .addViteApp("frontend", "./frontend")
    .withHttpEndpoint({ env: "PORT" })
    .withReference(api);

await builder.build().run();
```

For comparison, the *coming soon* python app host would look like this:
```py
from aspire_app import create_builder

with create_builder() as builder:
    api = builder.add_project("api", "./src/Api")
    builder.run()
```

The app host client (in typescript above) includes an auto-generated module ```./.aspire/modules/aspire.mjs``` (in your local project .aspire directory) containing the createBuilder's fluent API, along with any **integrations** that have been added.  Integrations can easily be added (examples shown below):
- ```aspire add redis```
- ```aspire add aws```
- ```aspire add postgresql```
- ```aspire add rabbitmq```

When integrations are added using the ```aspire add``` command, this ```aspire.mjs``` module is regenerated to include the exact fluent methods in your chosen language available for use inside your app host code (apphost.mts above).  This provides a strongly typed compiler checked integration story.

Note that aspire integrations themselves are authored in dotnet and delivered as nuget packages.  They are projected out to other languages via the Aspire Type System (ATS).  Under the covers the nuget packages run inside the aspire server app host and the app host client (in say typescript) communicates to the app host server via JSON-RPC (for languages such as javascript and python).  In dotnet itself the nuget packages are just used directly.  **The integration packages themselves are stored by default in the usual NuGet cache dir (~/.nuget)** managed entirely by Aspire even if there is no separate install of dotnet in the user's profile (so for a typescript or python developer).  This is just to avoid duplication of the nuget packages if a user is also using dotnet for actual development.

When an application starts up using ```aspire run``` it will launch the app host and the resource graph metadata will ultimately (via ```await builder.build().run();```) be sent to the backend DCP process which orchestrates the entire lifecycle, including configuring the distributed application, starting dependencies like node, python or dotnet processes, or starting required containers in the correct order.  DCP runs behind the scenes but implements a Kubernetes compatible API (it was written in Go and implements a Kubernetes-compatible API using Kubernetes libraries).  The Aspire Dashboard will be then be launched providing the consolidated view of your distributed application, along with consoles, metrics, logs, traces and control over individual resources (start, stop, etc).

Note that some app host languages like dotnet already have conventions that have been used by aspire.  For example:
- NuGet packages for integrations are referenced in the .csproj file.
- Dashboard startup URL/Port are configured in Properties/launchSettings.json

Note: dotnet single file apphosts without a project (```apphost.cs```) can include the integration package references directly:
```cs
#:package Aspire.Hosting.Redis@13.4.6
#:sdk Aspire.AppHost.Sdk
var builder = DistributedApplication.CreateBuilder(args);
builder.Build().Run();
```
Such a single file app would not use the launchSettings.json and instead use *apphost.run.json* and the same *aspire.config.json* file as used by typescript to configure the aspire dashboard start URL/port for the project.  Here is a typical aspire.config.json for a typescript project:
```json
{
  "appHost": {
    "path": "apphost.mts",
    "language": "typescript/nodejs"
  },
  "sdk": {
    "version": "13.4.6"
  },
  "profiles": {
    "https": {
      "applicationUrl": "https://localhost:17223;http://localhost:15020",
      "environmentVariables": {
        "ASPIRE_DASHBOARD_OTLP_ENDPOINT_URL": "https://localhost:21098",
        "ASPIRE_RESOURCE_SERVICE_ENDPOINT_URL": "https://localhost:22240"
      }
    }
  },
  "packages": {
    "Aspire.Hosting.Redis": "13.4.6"
  }
}
```
Note: You can see this aspire.config.json (for a typescript app host) contains a reference to the apphost itself, the aspire SDK version, and packages (```aspire add``` integrations) added to the project, and the startup URL/PORT for the dashboard when you use ```aspire run```.

## Client Integrations

When ```aspire add``` is used to add an integration, fluent APIs are automatically generated providing strongly typed access to those integrations inside the app host (authored in typescript or C#).  The app host is a development time project, and is not deployed to production.  

However the other (non app host) client projects need to be correctly wired up to the information provided via environment variables, such as open telemetry configuration, and URL/PORTs used when connecting to dependent services.   Because Aspire does not want to impose the requirement of a runtime or library on the client projects, a few options have been used.

For the Aspire default dotnet example templates a "ServiceDefaults" project is added and referenced by any other dotnet projects.  It provides a simple extension method
```builder.AddServiceDefaults();``` that can be used in dotnet projects to correctly consume the environment variables to correctly wire up OpenTelemetry emission and add some nice service discovery features to the default Http client so a URL like ```https+http://api``` will resolve to the project named *api*.  The templates ServiceDefaults project is deliberately kept in source form and intended for editing and refinement.  It is slightly over 100 lines of code that assist wiring everything up using the supplied environment variables with good defaults.

Templates for other clients like the typescript node examples often include ```instrumentation.ts``` and the python examples do similar to ensure everything is wired up correctly by default (in the templates).  Most development teams will want to maintain some configuration/service-defaults code that will be used to wire up everything via the aspire conventions.

There are also some **client integraitons** appearing for frameworks like dotnet allowing the client library to both be referenced along with automatic Aspire environment variable based configuration using something as simple as ```builder.AddRedisClient("cache");``` and the actual nuget package would be ```Aspire.StackExchange.Redis``` wrapping the normal ```StackExchange.Redis``` package and applying Aspire defaults (sometimes automatically injecting services to the DI configuration).  These client wrappers are optional and a team should decide if it is cleaner to use the normal packages and explicitly wire-up to environment variable or if they prefer the more succinct wrappers.  Similar client integration packages will likely start to appear for other languages, but just note they are usually merely wrappers of the main package (for say redis) along with a dozen or so lines of code configuring everything using the Aspire defaults.
