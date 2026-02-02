The simulator is a tool that allows you to interact with the state machine and see the state machine's behavior. Very useful for understanding a state machine's behavior.

# 🟰 Near Identical Behavior 🟰
The generated `.sim.html` simulator web page behaves _**identically**_ to your actual state machine (with a few notable exceptions below). The simulator runs the same logic as your target state machine except that it uses a JavaScript transpiler. This gives us very high confidence in the accuracy of the simulator (and we don't need to worry about keeping two implementations in sync).

## Quirks & Limitations
Here's a current listing of things to be aware of:

* No user action/guard code is run in the simulator. This is required because we allow user code to do anything (no restrictions).
    * It simply notes the user action code that would have run.
    * The simulator requires users to evaluate guard conditions manually.
    * See [discussion here](https://github.com/StateSmith/StateSmith/issues/381#issuecomment-3321414074) for more details.
* The simulator uses a 3rd party library (mermaid.js) to render the state machine. This library has limitations and doesn't render all state machine features correctly. However, the actual state machine will function correctly. See mermaid related bugs [here](https://github.com/StateSmith/StateSmith/issues?q=is%3Aissue+is%3Aopen+mermaid+label%3Abug).
* The advanced (and somewhat discouraged) custom `consume_event` feature [is currently ignored](https://github.com/StateSmith/StateSmith/issues/357).
* All simulator [issues](https://github.com/StateSmith/StateSmith/issues?q=is%3Aissue%20state%3Aopen%20simulator)...
* PRs welcome!

## Contributors
Special thanks to [@emmby](https://github.com/emmby) for bringing the simulator to life!
