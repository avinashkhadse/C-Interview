# C-Interview

A .NET Framework 4.7.2 C# console application demonstrating the Composite design pattern for asynchronous logging (`ILogger`) alongside an interactive login/logout flow.

## Tech Stack

- **Language:** C#
- **Framework:** .NET Framework 4.7.2 (Console Application)
- **Async & I/O:** `System.Threading.Tasks`, `System.IO`

## Key Features & Implementation

- **`ILogger` Interface & Implementations (`ILogger.cs`, `LogResult.cs`):**
  - `FileLogger`: Asynchronously appends timestamped log entries (`loggerGenerated.txt`) in the solution directory.
  - `ConsoleLogger`: Asynchronously writes timestamped log entries to the console.
  - `CompositeLogger`: Aggregates multiple `ILogger` instances, executes them concurrently via `Task.WhenAll`, and returns a combined `LogResult` (succeeds only if all loggers succeed, concatenating any error messages).
- **Interactive Console Flow (`Program.cs`):**
  - Prompts for User ID and Password, dynamically registers new users in an in-memory dictionary, and logs login, logout, and failed login attempts through `CompositeLogger`.

## Project Structure

```text
C-Interview/
├── InterviewTest.sln
└── InterviewConsoleTest/
    ├── InterviewConsoleTest.csproj
    ├── Program.cs              # Console UI and login/logout loop
    ├── ILogger.cs              # ILogger, FileLogger, ConsoleLogger, CompositeLogger
    ├── LogResult.cs            # Result model (Success, ErrorMessage)
    ├── App.config
    └── loggerGenerated.txt     # Sample generated log output
```

## Local Setup & Usage

### Prerequisites

- Windows with [.NET Framework 4.7.2](https://dotnet.microsoft.com/download/dotnet-framework/net472)
- Visual Studio (or MSBuild)

### Build & Run

1. Open `InterviewTest.sln` in Visual Studio and press **F5** (or **Ctrl+F5**), or build from the Developer Command Prompt:

```cmd
msbuild InterviewTest.sln /p:Configuration=Release
InterviewConsoleTest\bin\Release\InterviewConsoleTest.exe
```
