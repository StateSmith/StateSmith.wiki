This file enables debugging the current .csx file in vscode.

If you already have a `launch.json file`, just add the below configuration to it.

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "debug StateSmith code gen",
            "type": "coreclr",
            "request": "launch",
            "program": "${env:HOME}/.dotnet/tools/dotnet-script",
            "args": [
                "${workspaceRoot}/code_gen.csx" // you can also use "${file}" to debug active vscode file
            ],
            "windows": {
                "program": "${env:USERPROFILE}/.dotnet/tools/dotnet-script.exe",
            },
            "logging": {
                "moduleLoad": false
            },
            "cwd": "${workspaceRoot}",
            "stopAtEntry": false
        },
    ]
}
```

Note that `dotnet-script init` will generate a suboptimal file for Windows users, but it can fixed easily with the above config. Details [here](https://github.com/dotnet-script/dotnet-script/issues/697#issuecomment-2094336137).