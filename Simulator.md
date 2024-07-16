The simulator is a tool that allows you to interact with the state machine and see the state machine's behavior. Very useful for understanding a state machine's behavior.

Note the following limitations of this early simulator:
* No user action code is run in the simulator. It simply notes the user action code that would have run.
* The simulator requires users to evaluate guard conditions manually.
* The simulator uses a 3rd party library (mermaid.js) to render the state machine. This library has limitations and doesn't render all state machine features correctly. However, the actual state machine will function correctly. See mermaid related bugs [here](https://github.com/StateSmith/StateSmith/issues?q=is%3Aissue+is%3Aopen+mermaid+label%3Abug).
* It will improve over time. PRs welcome!
