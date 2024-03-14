## Development Environment

The DEH-EASYSML is developed using Visual Studio 2019 or later.

The following tools are used by the RHEA development team:

  - Visual Studio 2019 Professional (Community Edition will work as well) or later
  - Resharper Ultimate 2019.3 or later
  - Git Extensions

Prerequisite for development:
* Enterprise Architect software installed
* RegAsm installed

## Build

The DEH-EASYSML solution contains two *build* configurations:

  - debug: used while developing new features
  - release: used to create a build for release

If the build is done from scratch, comment out, inside the DEHEASysML.csproj, following lines

```
<RegisterForComInterop>true</RegisterForComInterop>
...
  <Target Name="AfterBuild">
      <Exec Command="C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe DEHEASysML.dll /codebase" ConsoleToMSBuild="true" WorkingDirectory="$(OutputPath)" />
  </Target>
  <Target Name="BeforeBuild">
      <Exec Command="C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe ReactiveUI.dll /tlb" ConsoleToMSBuild="true" WorkingDirectory="$(OutputPath)" />
      <Exec Command="C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe CDP4Dal.dll /tlb" ConsoleToMSBuild="true" WorkingDirectory="$(OutputPath)" />
  </Target>
```

Then build, un-comment lines and build again (do not use rebuild/clean functionalities).
Note that those lines can be commented while developping.

When releasing, please deploy the new version of the plugin by creating a new version of the MSI Installer