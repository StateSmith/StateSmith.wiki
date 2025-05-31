C# script files (*.csx) allow user scripts to be much less intrusive in your source code compared to C# projects.

Here's some helpful links:
* https://github.com/StateSmith/StateSmith/wiki/vscode-csx/
* https://github.com/StateSmith/StateSmith/wiki/vscode-csx-launch.json-file
* https://github.com/StateSmith/StateSmith/wiki/Using-c%23-script-files-(.CSX)-instead-of-solutions-and-projects

# Troubleshooting

## Troubleshooting - can't upgrade StateSmith nuget
I've run into this a few times when I want to use the latest StateSmith nuget that was released within the last few minutes.

You might see an error message like this:

```
Unable to restore packages from 'C:\Users\your_user\AppData\Local\Temp\dotnet-script\C\Users\some_path\your_project_dir\.\src\net6.0\script.csproj'
Make sure that all script files contains valid NuGet references
```

It appears to be a caching issue. Run the below command to fix.
```
dotnet nuget locals http-cache --clear
```
More nuget tips: https://github.com/StateSmith/StateSmith/wiki/nuget-tips


## Troubleshooting - weird errors
Try `dotnet script <your_script_file>.csx --isolated-load-context --debug --no-cache`

Example errors you might get:
```
Exception ReflectionTypeLoadException : Unable to load one or more of the requested types.
Method 'get_IsParamsArray' in type 'Microsoft.CodeAnalysis.CodeGeneration.CodeGenerationParameterSymbol' from assembly 'Microsoft.CodeAnalysis.Workspaces, Version=4.4.0.0,  
Culture=neutral, PublicKeyToken=31bf3856ad364e35' does not have an implementation.
Method 'get_PartialDefinitionPart' in type 'Microsoft.CodeAnalysis.CodeGeneration.CodeGenerationPropertySymbol' from assembly 'Microsoft.CodeAnalysis.Workspaces,
Version=4.4.0.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35' does not have an implementation.
Method 'get_AllowsRefLikeType' in type 'Microsoft.CodeAnalysis.CodeGeneration.CodeGenerationTypeParameterSymbol' from assembly 'Microsoft.CodeAnalysis.Workspaces,
Version=4.4.0.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35' does not have an implementation.
```

Related: https://github.com/StateSmith/StateSmith/issues/123

