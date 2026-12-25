# .NET Foundations — Interview Brush-up

A practical revision guide for C# and .NET developers. Examples are simplified and use generic applications.

## 1. What is .NET?

.NET is Microsoft's developer platform for building and running applications. Modern .NET is open source and cross-platform. It is not itself a programming language, compiler, IDE, or database.

| Component | Responsibility |
| --- | --- |
| C#, F#, Visual Basic | Languages used to express application logic |
| Compiler | Translates source code into IL and metadata in a typical managed build |
| Base Class Library (BCL) | General-purpose APIs such as collections, strings, IO, networking and tasks |
| CLR/runtime | Loads and executes managed code, provides memory management and other execution services |
| SDK | Development tools, compilers, CLI, build engine and targeting packs |
| Application frameworks | APIs and application structure for specific problems |

C# is widely used for general-purpose/backend applications; F# emphasizes functional programming; Visual Basic is commonly found in existing business applications. All can use the common .NET type system and libraries.

```csharp
Console.WriteLine("Hello, .NET!");
```

C# supplies the syntax, the BCL supplies Console.WriteLine, the compiler produces IL and metadata, and the runtime executes it.

## 2. Why is it called .NET?

It is a Microsoft brand, not an officially expanded acronym. The name was introduced in 2000 in the context of Microsoft's strategy for connected applications and internet services. .NET does not require an Internet connection to run an offline application.

## 3. Why was .NET created?

.NET offered a unified managed development environment. Earlier Windows applications often required more manual resource management and language-specific components, and deployment could involve difficult shared-DLL versioning problems.

| Problem | Solution |
| --- | --- |
| Manual management of object memory | Managed memory and garbage collection |
| Cross-language interoperability | Common IL, CTS and CLS |
| Repeated infrastructure code | Common libraries |
| Different execution models | CLR |
| Shared DLL version conflicts | Assembly identity, versioning and side-by-side deployment |

The original .NET Framework primarily targeted Windows. Modern cross-platform support became a major focus of .NET Core.

### Library vs framework

A library primarily provides reusable functionality. A framework typically also provides conventions, structure and control of some application lifecycle.

**Library:** your code decides when to call the library.

```csharp
var json = System.Text.Json.JsonSerializer.Serialize(new { Id = 1 });
Console.WriteLine(json);
```

**Framework:** you register or implement code, and the framework decides when to invoke it.

```csharp
[ApiController]
public class EmployeeController : ControllerBase
{
    [HttpGet("/employees")]
    public IActionResult GetEmployees() => Ok(new[] { "Alex" });
}
```

ASP.NET Core receives requests, performs routing and invokes the controller. EF Core provides object-relational mapping, query translation, change tracking, conventions, and extensibility. It also exposes methods that application code calls. The distinction is not absolute and is not based on codebase size.

### Inversion of Control (IoC) and DI

IoC is a design principle that transfers a specific control responsibility to an external component. It does not mean surrendering control of the whole application.

Without DI, a class creates its own dependency:

```csharp
public class ReportService
{
    private readonly EmailSender _sender = new();
}
```

With constructor DI, the dependency is supplied externally:

```csharp
public class ReportService
{
    private readonly IEmailSender _sender;

    public ReportService(IEmailSender sender)
    {
        _sender = sender;
    }
}
```

The class can still decide when to call the dependency; responsibility for constructing it has moved outside. A DI container can create and inject the dependency. Framework callbacks are another example of IoC: a workflow engine calls a registered activity's ExecuteAsync method at the appropriate point, or ASP.NET Core calls a controller.

An ordinary HTTP/gRPC call to another microservice delegates work but is not inherently IoC. Microservices is an architectural style; IoC is a design principle; DI is one technique for achieving IoC.

## 4. What is CLR?

CLR stands for Common Language Runtime. It is the managed execution engine, shared by supported languages. Modern .NET commonly uses CoreCLR.

Typical JIT-based flow:

```text
C# source (.cs)
   -> Roslyn compiler
Managed assembly (IL + metadata)
   -> CLR loads assembly
   -> JIT compiles methods
Native machine instructions
   -> CPU executes instructions
```

The runtime provides assembly loading, JIT compilation, allocation of managed objects, garbage collection, managed exception handling, type-system enforcement, threading facilities and interop. The CLR is software, not a CPU, and is not just a compiler or GC. The full runtime installation includes the execution engine plus libraries and hosting components.

## 5. IL and JIT

IL (Intermediate Language), also called CIL and historically MSIL, is a CPU-independent instruction language.

```csharp
static int Add(int a, int b) => a + b;
```

Illustrative IL:

```il
ldarg.0
ldarg.1
add
ret
```

A compiler emits IL and metadata. JIT (Just-In-Time) compilation translates IL to native instructions suitable for the current architecture, e.g. x64 or ARM64.

Typically a method is compiled when needed; subsequent calls can reuse the compiled code. A never-invoked method may never be compiled. Actual behavior includes inlining, tiered compilation, precompiled ReadyToRun code and runtime optimization.

Benefits: portable managed code where APIs/dependencies are compatible, a common instruction representation across languages, and runtime-specific optimization. .NET also supports ahead-of-time compilation (Native AOT); JIT is not mandatory for all deployment models.

## 6. CTS (Common Type System)

CTS specifies the .NET type system, including type definitions, value and reference types, inheritance, accessibility, and compatibility rules. Compilers and the runtime implement the specification.

| Language | Syntax | Underlying .NET type |
| --- | --- | --- |
| C# | int | System.Int32 |
| Visual Basic | Integer | System.Int32 |
| F# | int | System.Int32 |

```csharp
int a = 10;
System.Int32 b = 10;
Console.WriteLine(a.GetType() == b.GetType()); // True
```

CTS defines types and their rules, not an executable software component.

## 7. CLS (Common Language Specification)

CLS is a set of interoperability rules based on a subset of CTS features. Not every language must support every CTS feature.

For example, a public API containing a C# uint (System.UInt32) is valid CTS but not CLS-compliant.

```csharp
using System;

[assembly: CLSCompliant(true)]

public class Counter
{
    public uint GetCount() => 100; // Compiler can warn about CLS compliance.
}
```

A library may use non-CLS-compliant types internally. CLS compliance primarily matters for externally visible contracts intended for broad language compatibility.

- CTS: what types and rules are supported.
- CLS: the common rules to follow when exposing interoperable APIs.
- CLR: the software executing managed code.

## 8. .NET SDK vs Runtime

SDK = tools to create, restore, build, test, publish and run projects. It includes a runtime, but a runtime can be installed without the full SDK.

| Tool | Purpose |
| --- | --- |
| Roslyn | C# and Visual Basic compiler |
| MSBuild | Build orchestration, project evaluation and targets |
| NuGet | Package restoration and dependency resolution |
| CLI | Command interface |
| Targeting packs | Reference assemblies for compile-time framework APIs |

The F# compiler also ships with the SDK. The runtime supplies the JIT, GC, hosting and runtime libraries required for execution.

```bash
dotnet --list-sdks
dotnet --list-runtimes
dotnet --info
```

A development/build environment usually needs the SDK. A production environment running a framework-dependent artifact needs only the appropriate runtime (including the ASP.NET Core shared framework for typical ASP.NET Core apps). A self-contained artifact carries its runtime.

## 9. Compilation vs build

Compilation translates source into another representation, checks syntax and type rules, and generates an assembly. Building is broader: evaluates project settings, restores/resolves references, processes resources, compiles projects and copies outputs.

Roslyn compiles C# into IL and metadata. MSBuild coordinates the complete build. A build can fail after successful compilation, e.g. when copying output files fails.

## 10. What happens during dotnet build?

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
  </ItemGroup>
</Project>
```

```text
dotnet CLI
  -> MSBuild evaluates the project and build configuration
  -> NuGet restore (unless skipped; cache may avoid downloading)
  -> Resolve references; build required project references
  -> Roslyn compiles sources into assembly
  -> Other build tasks generate/copy output files
```

Some tasks may be skipped when outputs are already current. Build tools themselves run on .NET, but building does not normally execute application business logic. Source generators and custom build tasks may execute code during builds.

| Command | Purpose |
| --- | --- |
| dotnet restore | Restore package dependencies |
| dotnet build | Build project |
| dotnet run | Build if necessary (by default), then launch |
| dotnet publish | Prepare deployable artifacts |
| dotnet test | Build and run tests |

Debug typically favors debugging and disables compiler optimization; Release typically enables optimization. Both can produce PDBs.

## 11. Assemblies, metadata and manifest

An assembly is .NET's logical unit of compiled code, identity and versioning. A normal managed DLL is one physical file representing an assembly.

```csharp
public class Calculator
{
    public int GetSalary() => 50000;
}
```

A normal class library build could generate Calculator.dll, containing:

| Component | Example |
| --- | --- |
| IL | Instructions loading 50000 and returning |
| Type metadata | Public Calculator type; GetSalary returns System.Int32 |
| Assembly manifest | Assembly identity/version and referenced assemblies |
| Resources | Optional embedded files |

The manifest is itself part of the assembly metadata.

Another project's compiler reads reference-assembly metadata to resolve the method signature. It rejects assigning GetSalary() to a string without conversion. It does not require the original C# source. At runtime, the CLR resolves the assembly/method and the JIT compiles its IL as needed.

### What is a DLL?

DLL means Dynamic Link Library. It is a general file type for reusable compiled code/data/resources, not a .NET-specific concept.

- A managed C# DLL normally contains IL and metadata and represents an assembly.
- A native C/C++ DLL can contain native machine code and is not necessarily a .NET assembly.
- An assembly need not be a DLL: a managed executable can also be an assembly.

The distinction: DLL is a physical file type; assembly is the logical .NET identity and packaging unit.

## 12. DLL vs EXE, AppHost, and dotnet run

A class library normally has no application entry point. An executable application has a managed entry point.

```csharp
// Console application
public class Program
{
    public static void Main(string[] args)
    {
        Console.WriteLine("Application started");
    }
}
```

Typical modern .NET executable project output on Windows:

| File | Responsibility |
| --- | --- |
| Calculator.App.dll | Managed application IL, metadata, entry point |
| Calculator.App.exe | Native application-specific launcher (AppHost) |
| Calculator.App.deps.json | Dependency information |
| Calculator.App.runtimeconfig.json | Runtime/framework requirements and settings |
| Calculator.App.pdb | Debugging symbols |
| Calculator.Domain.dll | A referenced class library, if present |

The runtime doesn't execute C# source directly. It needs the host to start it.

```text
dotnet Calculator.App.dll  -> general-purpose dotnet host
Calculator.App.exe         -> application-specific native AppHost
Both                       -> hosting infrastructure -> runtime -> managed entry point
```

AppHost knows the associated application DLL and directly initializes the hosting infrastructure. It does not need to spawn a separate dotnet command. On Linux, the executable generally has no .exe extension.

AppHost makes a .NET application launch like a normal native executable (e.g. double-click). It is platform-specific and is not ASP.NET Core's IHost/WebApplication. For a framework-dependent application, AppHost generation can be disabled using UseAppHost=false.

| Invocation | Builds project? | SDK needed? |
| --- | --- | --- |
| dotnet run | Yes by default | Yes |
| dotnet run --no-build | No | Yes |
| dotnet Calculator.App.dll | No | No |
| Calculator.App.exe | No | No |

The latter two operate on compiled output and require a compatible runtime for a framework-dependent app. If source files have changed but you haven't rebuilt, running compiled output uses the previous code.

## 13. Managed and unmanaged code

Managed code executes under the management of the CLR. Native unmanaged code executes outside this management, e.g. ordinary native C++ code.

The difference is **not** whether the instructions are IL or CPU machine code. JIT-generated native instructions are still managed code because runtime services continue to apply.

GC manages managed memory, not every external resource. Managed applications can call native libraries via mechanisms such as P/Invoke.

## 14. .NET Framework, .NET Core and modern .NET

| Platform | History | Characteristics |
| --- | --- | --- |
| .NET Framework | Released 2002 | Original Windows-oriented implementation; supported versions remain maintained |
| .NET Core | Released 2016 | New cross-platform, open-source implementation for modern deployment |
| Modern .NET | .NET 5 in 2020 onward | Continuation of .NET Core, now the main platform |

.NET Core versions progressed through 3.1, then .NET 5 followed by successive annual major versions. Version 4 was skipped to avoid confusion with .NET Framework 4.x. ASP.NET Core and EF Core retained their names.

In job descriptions:

- **C#:** programming language, syntax, OOP, async, generics.
- **.NET / .NET Core:** runtime, libraries, SDK, platform concepts and modern cross-platform development. Some employers still say .NET Core when referring to .NET 8, 10 or later. Check whether legacy .NET Framework experience is specifically required.
- **ASP.NET Core:** web development framework for requests, routing, controllers, middleware, authentication and responses.
- **EF Core:** object-relational mapper and associated data access functionality.

## 15. .NET Standard

.NET Standard is a **versioned API specification**, not a runtime or an implementation. It defines a common framework API contract implemented by compatible .NET platforms.

```xml
<TargetFramework>netstandard2.0</TargetFramework>
```

A library targeting .NET Standard 2.0 can be referenced by compatible .NET Framework, .NET Core and modern .NET projects; its dependencies must also be compatible. The consuming runtime provides actual implementations and executes the library.

Think of it as a contract: defining available APIs rather than providing their implementation. It is not a rule that automatically includes the common subset of every .NET release forever.

If all consumers use modern .NET, directly targeting an appropriate modern .NET version is usually better. .NET Standard 2.0 is useful for libraries requiring compatibility with older implementations. There is no ".NET Standard runtime".

## 16. Target frameworks, SDK compatibility, and release support

A Target Framework Moniker (TFM) declares the intended framework/API surface for compilation and dependency compatibility.

```xml
<TargetFramework>net8.0</TargetFramework>
```

Examples: net48, netcoreapp3.1, netstandard2.0, net8.0, net10.0.

A reusable library can multi-target:

```xml
<TargetFrameworks>net8.0;net10.0</TargetFrameworks>
```

This creates separate compile outputs, allowing framework-specific features when appropriate.

| SDK | Target framework | Build? |
| --- | --- | --- |
| 8 | net8.0 | Yes |
| 8 | net10.0 | No (unsupported TFM) |
| 10 | net8.0 | Generally yes (with targeting pack) |
| 10 | net10.0 | Yes |

With the .NET 10 SDK targeting net8.0, the generated output still targets .NET 8. By default, a framework-dependent .NET 8 application needs a compatible .NET 8 runtime; an installed .NET 10 runtime does not automatically satisfy a .NET 8 application unless appropriate roll-forward is configured.

Separate these concepts:

- SDK version: installed build tooling and compiler.
- TFM: framework API surface and intended framework.
- C# language version: syntax features; defaults depend on target framework (e.g. C# 12 on net8.0).
- Runtime: execution services and optimizations.

### LTS vs STS

Modern .NET has an annual major-release cadence. Microsoft alternates long-term support (LTS, even-numbered modern major versions) and standard-term support (STS, odd-numbered releases). As of December 2026, policy specifies three years of LTS support and two years of STS support; historical policy differed.

Support means applicable servicing, security fixes and support while using a current patch. End of support does not suddenly stop an application from functioning. It means that regular vendor patches/support are no longer promised, creating security and compliance risk.

Why alternate? Enterprises can schedule fewer major upgrades, while yearly releases deliver improvements promptly. Maintaining every major version for a longer period would require more simultaneous servicing effort. STS is production-ready, not a beta. Choose a supported release based on upgrade cadence, compatibility and maintenance needs.

Check the official support policy for current end-of-support dates rather than memorizing dates that become outdated.

## 17. Publish: framework-dependent vs self-contained

```bash
# Framework-dependent publish
dotnet publish -c Release --self-contained false

# Self-contained, specific operating system and architecture
dotnet publish -c Release -r linux-x64 --self-contained true
```

| | Framework-dependent | Self-contained |
| --- | --- | --- |
| Runtime | Installed separately | Distributed with the application |
| Size | Smaller artifact | Larger artifact |
| Patching | Update compatible installed runtime and restart | Republish/redeploy with patched bundled runtime |
| Platform | Portable DLL if dependencies permit; apphost is platform-specific | Published for a specific runtime identifier |
| OS dependencies | May be required | May still be required |

Self-contained deployment still normally uses the CLR, JIT and GC. It is **not** the same as Native AOT or single-file publishing.

Why not always bundle the runtime? Consider five applications, each 20 MB, with an illustrative runtime size of 80 MB. With a shared runtime installation the total is 180 MB, whereas five independent bundled copies total 500 MB. Real storage depends on container/image layering, filesystem deduplication and deployment details. A shared installation can also simplify runtime security patching. Self-contained deployment gives control over each application's runtime and reduces server-side .NET installation requirements.

Both are valid choices. Use framework-dependent deployment for centrally managed runtimes or suitable runtime container images; consider self-contained when you cannot rely on an installed runtime or need specific runtime isolation.

## Quick interview self-check

1. Is .NET a language? No; C# is the language and .NET is the platform.
2. Does invoking a microservice automatically demonstrate IoC? No.
3. What calls a controller method? The ASP.NET Core framework; this illustrates IoC.
4. Does JIT compilation mean managed code becomes unmanaged? No.
5. Does building always execute application business logic? No.
6. Which tool orchestrates a build, and which compiles C#? MSBuild and Roslyn.
7. Does every DLL represent a managed assembly? No.
8. Why does an executable project produce a DLL? It typically contains managed IL and the entry point; a host launches it.
9. Is AppHost mandatory for framework-dependent deployment? No.
10. Can an installed runtime run dotnet build? Not without an SDK.
11. Can you run a .NET Standard library using a .NET Standard runtime? No such runtime exists.
12. Can a .NET 10 SDK build a net8.0 project? Generally yes.
13. Can a .NET 8 SDK build net10.0? No.
14. What happens when a release reaches end of support? The application may continue running, but vendor servicing/support ends.
15. Does self-contained deployment eliminate the CLR? No; it bundles the runtime.

## Official references

- [Introduction to .NET](https://learn.microsoft.com/dotnet/core/introduction)
- [.NET implementations](https://learn.microsoft.com/dotnet/fundamentals/implementations)
- [.NET Standard](https://learn.microsoft.com/dotnet/standard/net-standard)
- [Assemblies in .NET](https://learn.microsoft.com/dotnet/standard/assembly/)
- [.NET CLI](https://learn.microsoft.com/dotnet/core/tools/)
- [.NET application publishing](https://learn.microsoft.com/en-us/dotnet/core/deploying/)
- [.NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy)
