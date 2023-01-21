# These instructions work for Windows, Linux, mac
Please report if you have any issues.

# Install `dotnet`
Type `dotnet --version` on the command line to see if you have the C# [dotnet 6 sdk (or newer) installed](https://dotnet.microsoft.com/en-us/download/dotnet/sdk-for-vs-code).

If not, download using the link above.
```console
dotnet --version
6.0.401
```

# Install `dotnet-script`
This isn't technically required, but new tutorials will be using dotnet-scripts instead of full blown c# solutions and projects. It is much cleaner.

Install the `dotnet-script` tool with the below command:
```bash
dotnet tool install -g dotnet-script
```

## (optional) Windows registering c# script files (.csx)
If you would like to be able to run .csx files like an executable (double click to run, command line...), type in the following command:

```powershell
dotnet script register
```

Linux automatically detects how to run .csx files if they start with a proper shebang: `#!/usr/bin/env dotnet-script`

More info on [c# scripts here](https://github.com/dotnet-script/dotnet-script) if you are interested.
