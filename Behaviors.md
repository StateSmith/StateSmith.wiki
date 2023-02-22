Any state machine state or vertex can have behaviors.

A behavior could be a transition from one state to another or it could be an action to take without transitioning between states.

The below image shows 3 different types of behaviors:
* the `ON1` state will transition to `ON2` when the `INCREASE` event is dispatched
* the `ON1` state will run the code `light_on1()` when the state is entered.
* the `ON1` state will also increment variable `count` when the `ev1` event is dispatched.

![image](https://user-images.githubusercontent.com/274012/220501001-aa0c32cd-9482-46ad-8d9b-e168b16b3de2.png)

## General Behavior Syntax
Each state behavior can have:
- a **trigger**: can be `enter`, `exit`, an event like `do` or a user specified event. User events can be any identifier that is a valid variable name. Regex: `[a-zA-z_]\w*`
- a **guard** condition: any code that will evaluate to a boolean. If it evaluates to false, the behavior is not taken. Guard code should not have any side effects.
- an **action**: code that will be executed if the behavior is taken.
- a **transition** : transitions are drawn in the diagram.

The syntax follows the UML 2.0 state machine syntax with a few improvements.

`trigger(s)` `[` `guard_code` `]` `/` `action-code`

Examples:
- `SOME_EVENT1 [some_guard_code] / some_action();`
- `SOME_EVENT2 [some_guard_code()]`
- `BLINK` - blink event
- `[some_guard_code] / some_action();`
- `[some_guard_code]`
- `/ some_action();`
- `/ { some_action(); more_action(); }`