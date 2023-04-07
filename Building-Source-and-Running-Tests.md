# Recommended IDE
I recommend the free edition of [Visual Studio](https://visualstudio.microsoft.com/downloads/). It is much better that vscode for hacking on large projects like StateSmith. It is `free` for open source collaborators.

# Using Linux or vscode
`cd` or open vscode in the StateSmith `./src` directory.

Run command `dotnet build` to build. Might need to run it a few times for everything to get resolved.
Run command `dotnet test` to test.

# Testing

## Requirements
The test project uses C# 7 preview features like Raw string literals: https://devblogs.microsoft.com/dotnet/csharp-11-preview-updates/#raw-string-literals

To get this to work with Visual Studio, see here: https://stackoverflow.com/questions/71355817/has-anyone-got-net-7-0-to-work-with-visual-studio-2022-professional

Make sure you also update Visual Studio 2022. Visual Studio Version 17.4.4 works.

## Culture Number Format Setting
If your culture uses something other than a period for a decimal point, some of the unit tests may fail. This issue [#159](https://github.com/StateSmith/StateSmith/issues/159) has been solved for users though. Not sure how to apply that solution to all unit tests efficiently.

## Running Unit Tests
Open the test explorer in Visual Studio.

![image](https://user-images.githubusercontent.com/274012/218225543-4cf390a7-4816-45c5-9428-21f305eb0d9a.png)

Then click on the green arrows to run the selected/all tests.

![image](https://user-images.githubusercontent.com/274012/218225643-b7e7389b-e81c-4385-8740-7af57e136a3a.png)

## Updating Examples
If you want to see how your changes will affect example projects run this command from a Linux or WSL terminal:

```bash
afk:StateSmith$ ./examples/code-gen-all.sh 1
```

Then use git to see if any of the example projects generated new code.

https://github.com/StateSmith/StateSmith/blob/b7be4c5f6c4b3c06b50e851db381a4811c2bfeb3/examples/code-gen-all.sh

## Specification Tests
The specification tests take a while to run because they actually generate C99 code, compile it with gcc, run the executable with input events and confirm the output is as expected. You might choose to not run them unless you need to (they are a bit slow).

![image](https://user-images.githubusercontent.com/274012/218226995-589b0aba-55ff-4ab1-a2b6-a3494340313e.png)

The test fixtures around the specification tests are a bit complex. This is because they are structured to allow testing future output languages (like python, js, C#...) with minimal effort.

### Windows
If you are on Windows (like me), the specification tests will try to use [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) and [gcc](https://itslinuxfoss.com/install-gcc-ubuntu-22-04/).

You will also probably have to run the specification tests twice. See [this issue](https://github.com/StateSmith/StateSmith/issues/142).

### Linux/mac
Install gcc and you should be good to go.
