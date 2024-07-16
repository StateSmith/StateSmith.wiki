Initial support has been added and is working in the examples below. Please open a ticket or comment on [issue 21](https://github.com/StateSmith/StateSmith/issues/21) if you run into any problems or need additional features.

The workflow is the same as for other diagram file types. Just feed StateSmith a PlantUML input file: 
* `.pu`
* `.puml`
* `.plantuml`

## Note
StateSmith treats state name and event names as case insensitive, but case matters to PlantUML. This isn't a big deal, just use consistent casing in your PlantUML diagram.

## Examples
See https://github.com/StateSmith/StateSmith-examples

## Somewhat strict parsing
The PlantUML format is very flexible. To ensure that we import the diagram correctly, we throw a parse error
if we encounter something unexpected.

For example, if you try to use an inline color like `[*] -> LED_OFF #brown`, you'll get this error message:

```
StateSmith Runner - Compiling file: `src/blinky1_printf_sm.plantuml`
Exception thrown: 'Antlr4.Runtime.InputMismatchException' in Antlr4.Runtime.Standard.dll
line 10:15 mismatched input '#' expecting LINE_ENDER
Exception FormatException : PlantUML input failed parsing. Reason(s):
  - mismatched input '#' expecting LINE_ENDER at line 10 column 15. Offending symbol: `#`.
StateSmith Runner - finished with failure.
```

## Supported diagram elements:
- initial states
- simple/composite states
- transitions
- stereotypes
- notes (short/long/floating)

## Ignored diagram elements:
- `hide empty description`
- `title *` (thanks [@yongzhy](https://github.com/StateSmith/StateSmith/issues/216))
- `scale *`
- `skinparam *`
- `skinparam <identifier> {*}`
- single line comments
- multiline line comments (allowed to be anywhere)

## Tips:
- You can split complex state machines into multiple smaller PlantUML files using PlantUML preprocessing. See [issue 213](https://github.com/StateSmith/StateSmith/issues/213).

## Need more PlantUML syntax?
See [Contributing: PlantUML](https://github.com/StateSmith/StateSmith/wiki/Contributing:-PlantUML).

## New to PlantUML?
https://plantuml.com/state-diagram