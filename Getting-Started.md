# Getting started

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Prerequisites

The README documents Windows and Linux packages and .NET 8 source builds. Check the actual release and its instructions rather than treating a source screenshot as a verified installer.

## First useful path

1. Choose the installation path in the README or build from source.
2. Select a scenario, use the supplied demonstration values or authorized measurement data, and follow the calculation/uncertainty workflow.
3. Review units, corrections and assumptions before exporting CSV or DOCX.

Run from the cloned repository root unless a command changes directory:

~~~powershell
dotnet restore CrosstalkAnalyzer.sln
dotnet build CrosstalkAnalyzer.sln -c Release
dotnet run --project CrosstalkAnalyzer.csproj
~~~

[Read the complete source README](https://github.com/haribo841/Electromagnetic-Compatibility/blob/190274414a34aff9e01d30837178f530d7792961/README.md) before changing versions, configuration or input data.

## Before running anything

Preserve units and original data on import. Do not interpret a computed margin as independent certification of a real device. The internal project name CrosstalkAnalyzer remains in the solution and build commands.
