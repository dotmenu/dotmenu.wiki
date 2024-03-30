# .NET CLI

```
dotnet add package Natesworks.Dotmenu --version 1.0.0
```

# Adding directive

After installing for the package to work you must add the Natesworks.DotMenu directive.

```cs
using Natesworks.DotMenu;
```

# Package Manager Console in Visual Studio

```
NuGet\Install-Package Natesworks.Dotmenu -Version 1.0.0
```

# PackageRefrence

Add this to your project file.

```
<PackageReference Include="Natesworks.Dotmenu" Version="1.0.0" />
```

# Paket

```
paket add Natesworks.Dotmenu --version 1.0.0
```

# Script & Interactive

```
#r "nuget: Natesworks.Dotmenu, 1.0.0"
```

# Cake

```
#addin nuget:?package=Natesworks.Dotmenu&version=1.0.0
```

```
#tool nuget:?package=Natesworks.Dotmenu&version=1.0.0
```