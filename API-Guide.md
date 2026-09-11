To integrate your mod with CUButt, simply add the `CUButtAPI.cs` file and declare a soft dependency in your mod.
```csharp
[BepInDependency("seew.casualtiesunknown.cubutt", BepInDependency.DependencyFlags.SoftDependency)]
```

All interaction with CUButt is safely handled through this file. If CUButt is not installed, the methods provided by this file will simply do nothing.

A guide on how to use the API can be found below.

