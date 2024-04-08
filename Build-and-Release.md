## Development Environment

The DEH-EASYSML is developed using Visual Studio 2019 or later.
Visual Studio has to be launch as Admin.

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

If the build is done from scratch, comment out, inside the DEHEASysML.csproj, following line

```
<RegisterForComInterop>true</RegisterForComInterop>
```
 After building, launch a Command Line terminal as Admin at the build location and run following commands:
 
```
C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe ReactiveUI.dll /tlb
C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe CDP4Dal.dll /tlb
C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe DEHEASysML.dll /codebase
```

Then build, un-comment the _RegisterForComInterop_ line.

When releasing, please deploy the new version of the plugin by creating a new version of the MSI Installer