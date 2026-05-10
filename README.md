# 2D Rectangle Optimization

Windows desktop application built with **Windows Forms** on **.NET 10**. This repository is associated with coursework or experiments around two-dimensional rectangles; the Visual Studio project is named **MidTerm**. The current codebase is the standard WinForms template (main window only—no rectangle-specific logic yet).

**Repository:** [github.com/Naso01/2D-Rectangle-Optimization](https://github.com/Naso01/2D-Rectangle-Optimization)

---

## Prerequisites

- [**.NET 10 SDK**](https://dotnet.microsoft.com/download) (matches `net10.0-windows` in the project file).
- **Windows** (Windows Forms targets the Windows desktop).
- Optional: **Visual Studio 2022** (17.8+ recommended for .NET 10 tooling), or **Visual Studio Code** with the C# extension.

---

## Repository layout

Every tracked project file and its role:

| Path | Role |
|------|------|
| [MidTerm.slnx](MidTerm.slnx) | Solution file listing the MidTerm project. |
| [MidTerm/MidTerm.csproj](MidTerm/MidTerm.csproj) | SDK-style project: executable, `net10.0-windows`, Windows Forms, nullable reference types and implicit usings enabled. |
| [MidTerm/Program.cs](MidTerm/Program.cs) | Application entry point: initializes app configuration and runs `Form1`. |
| [MidTerm/Form1.cs](MidTerm/Form1.cs) | Partial `Form1` class; constructor calls `InitializeComponent()`. |
| [MidTerm/Form1.Designer.cs](MidTerm/Form1.Designer.cs) | Designer-generated form: default client size 800×450, title `Form1`, font-based auto scaling. |
| [MidTerm/Form1.resx](MidTerm/Form1.resx) | Form resources (standard WinForms `.resx` format). |
| [.gitignore](.gitignore) | Ignores build outputs (`bin/`, `obj/`), `.vs/`, logs, NuGet artifacts, and other Visual Studio / .NET generated files. |
| [.gitattributes](.gitattributes) | Sets `* text=auto` for consistent line endings across platforms. |

---

## Build and run

From the repository root:

```powershell
dotnet build MidTerm.slnx
```

Or build the project directly:

```powershell
dotnet build MidTerm/MidTerm.csproj
```

Run the application:

```powershell
dotnet run --project MidTerm/MidTerm.csproj
```

---

## Open in Visual Studio

Open [MidTerm.slnx](MidTerm.slnx). Visual Studio will load the **MidTerm** WinForms project.

---

## Project settings

Key properties from [MidTerm/MidTerm.csproj](MidTerm/MidTerm.csproj):

```xml
<OutputType>WinExe</OutputType>
<TargetFramework>net10.0-windows</TargetFramework>
<Nullable>enable</Nullable>
<UseWindowsForms>true</UseWindowsForms>
<ImplicitUsings>enable</ImplicitUsings>
```

---

## Architecture

At startup, `Program.Main` initializes the application host, then starts the main form:

```mermaid
flowchart LR
  Main[Program.Main] --> Init[ApplicationConfiguration.Initialize]
  Init --> Run[Application.Run new Form1]
  Run --> Form1[Form1 partial class]
  Form1 --> Designer[Form1.Designer.cs InitializeComponent]
```

- **Program.cs** — `STAThread` entry, `Application.Run(new Form1())`.
- **Form1** — Split between hand-written code (`Form1.cs`) and designer output (`Form1.Designer.cs`); resources in `Form1.resx`.

---

## License

No license file is included in this repository; rights and reuse terms are not specified here.
