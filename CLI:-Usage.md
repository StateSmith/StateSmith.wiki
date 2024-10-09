### Create a new project
Issue the following command.
```
ss.cli create
```

This will bring up a wizard that guides you through quickly creating a new StateSmith project. It remembers your choices for the next time you run the command so you should only need to enter in the project name and then hit enter a few times to create a new project.

Here's a [2 minute video](https://www.youtube.com/watch?v=niiIDh5GHy0) showing it in action with a bit of extra advice.

![](https://github.com/user-attachments/assets/7c00c5f5-baa3-4c25-94e4-53ac87069615)


<br>


### Run Code Generation
The `run` verb has numerous options.

Run code gen recursively in the current directory:
```sh
ss.cli run -hr
```

#### More options
```sh
ss.cli run --help
```

```
  -h, --here         Runs code generation in this directory.

  -b, --rebuild      Ensures code generation is run. Ignores change detection.

  -u, --up           Searches upwards for manifest file.

  -r, --recursive    Recursive. Can't use with -i.

  -x, --exclude      Glob patterns to exclude

  -i, --include      Glob patterns to include. ex: `**/src/*.csx`. Can't use
                     with -r.
<snip...>
```


<br>

### Version Info
```sh
ss.cli --version
```
You should see output similar to the following:

```
Using settings directory: /home/afk/.local/share/StateSmith.Cli
StateSmith.Cli 0.14.0+355742942da782ea2fa41b89efb45b9542e6cc79
```



<br>


### More Usage Info
You can run `ss.cli` by itself to bring up a menu of options. You can also run `ss.cli --help` to see a list of available verbs.


```sh
ss.cli --help
```

You should see output similar to the following:

```
Usage:

  run       Run StateSmith code generation.

  create    Create a new StateSmith project from template.
  
  setup     Set up vscode for StateSmith & csx files.

To get help for a specific verb, use the command name followed by --help
```

<br>

## Manifest files [optional]
Here's an older video walkthough that is missing many new features, but it explains manifest files well.<br>
https://www.youtube.com/watch?v=2y1tLmNpz78


<br>

## Ignore Files
If you have a diagram or .csx file that you don't want `ss.cli` to try and use, you can put the below special string anywhere in that document.
```
statesmith.cli-ignore-this-file
```

You can also manually use the `ss.cli run` exclude option: `-x, --exclude`


<br>

## more info
See [CLI Wiki Root Page](https://github.com/StateSmith/StateSmith/wiki/CLI:-Command-Line-Interface)
