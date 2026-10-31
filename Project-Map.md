# Project map and checks

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Source layout

The following entries were present in the inspected source snapshot. Build caches, generated output and personal/private archive names are not advertised as product components.

| Location | Entry type |
| --- | --- |
| [.gitattributes](https://github.com/haribo841/Electromagnetic-Compatibility/blob/190274414a34aff9e01d30837178f530d7792961/.gitattributes) | Versioned file |
| [.gitignore](https://github.com/haribo841/Electromagnetic-Compatibility/blob/190274414a34aff9e01d30837178f530d7792961/.gitignore) | Versioned file |
| [App.axaml](https://github.com/haribo841/Electromagnetic-Compatibility/blob/190274414a34aff9e01d30837178f530d7792961/App.axaml) | Versioned file |
| [App.axaml.cs](https://github.com/haribo841/Electromagnetic-Compatibility/blob/190274414a34aff9e01d30837178f530d7792961/App.axaml.cs) | Versioned file |
| [Assets](https://github.com/haribo841/Electromagnetic-Compatibility/tree/190274414a34aff9e01d30837178f530d7792961/Assets) | Directory |
| [Controls](https://github.com/haribo841/Electromagnetic-Compatibility/tree/190274414a34aff9e01d30837178f530d7792961/Controls) | Directory |
| [CrosstalkAnalyzer.csproj](https://github.com/haribo841/Electromagnetic-Compatibility/blob/190274414a34aff9e01d30837178f530d7792961/CrosstalkAnalyzer.csproj) | Versioned file |
| [CrosstalkAnalyzer.sln](https://github.com/haribo841/Electromagnetic-Compatibility/blob/190274414a34aff9e01d30837178f530d7792961/CrosstalkAnalyzer.sln) | Versioned file |
| [Documentation](https://github.com/haribo841/Electromagnetic-Compatibility/tree/190274414a34aff9e01d30837178f530d7792961/Documentation) | Directory |
| [LICENSE](https://github.com/haribo841/Electromagnetic-Compatibility/blob/190274414a34aff9e01d30837178f530d7792961/LICENSE) | Versioned file |
| [Models](https://github.com/haribo841/Electromagnetic-Compatibility/tree/190274414a34aff9e01d30837178f530d7792961/Models) | Directory |
| [NuGet.Config](https://github.com/haribo841/Electromagnetic-Compatibility/blob/190274414a34aff9e01d30837178f530d7792961/NuGet.Config) | Versioned file |
| [Program.cs](https://github.com/haribo841/Electromagnetic-Compatibility/blob/190274414a34aff9e01d30837178f530d7792961/Program.cs) | Versioned file |
| [Properties](https://github.com/haribo841/Electromagnetic-Compatibility/tree/190274414a34aff9e01d30837178f530d7792961/Properties) | Directory |
| [README.md](https://github.com/haribo841/Electromagnetic-Compatibility/blob/190274414a34aff9e01d30837178f530d7792961/README.md) | Versioned file |
| [Services](https://github.com/haribo841/Electromagnetic-Compatibility/tree/190274414a34aff9e01d30837178f530d7792961/Services) | Directory |
| [Tests](https://github.com/haribo841/Electromagnetic-Compatibility/tree/190274414a34aff9e01d30837178f530d7792961/Tests) | Directory |
| [ViewLocator.cs](https://github.com/haribo841/Electromagnetic-Compatibility/blob/190274414a34aff9e01d30837178f530d7792961/ViewLocator.cs) | Versioned file |
| [ViewModels](https://github.com/haribo841/Electromagnetic-Compatibility/tree/190274414a34aff9e01d30837178f530d7792961/ViewModels) | Directory |
| [Views](https://github.com/haribo841/Electromagnetic-Compatibility/tree/190274414a34aff9e01d30837178f530d7792961/Views) | Directory |
| [app.manifest](https://github.com/haribo841/Electromagnetic-Compatibility/blob/190274414a34aff9e01d30837178f530d7792961/app.manifest) | Versioned file |

## Checks and evidence

The repository has separate calculation and UI check applications. Their examples support laboratory workflows and do not replace calibrated measurements, instructor approval or regulatory assessment.

The repository documents these check commands:

~~~powershell
dotnet run --project Tests/CrosstalkAnalyzer.CalculationChecks -c Release
dotnet run --project Tests/CrosstalkAnalyzer.UiTests -c Release
~~~

This wiki publication verifies documentation structure and references. It does not rerun the entire application or claim that old source, installer packages, external datasets, model weights or credentials were validated.

## Boundaries

Preserve units and original data on import. Do not interpret a computed margin as independent certification of a real device. The internal project name CrosstalkAnalyzer remains in the solution and build commands.
