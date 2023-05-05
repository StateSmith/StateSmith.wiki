When an event is dispatched to a state machine, the active state first gets a chance to handle it. If it doesn't handle the event, then its parent gets a chance... all the way up to the state machine root.

An event EV1 is handled/consumed if a state has a behavior with trigger EV1 and either no guard or a guard that evaluates to true.

See the `Consuming Events` [example online](https://statesmith.github.io/fundamentals-1/).

# The `do` Event Is Special
There is one exception - the do event. The do event is special in that state behaviors don't normally consume it. This allows child and parent states to do some work all the way up the chain similar to UML behavior, but without a [bunch of issues](https://github.com/StateSmith/StateSmith/discussions/194). If we are in state `C` for the below diagram, dispatching the `do` event will cause the following code to be run:
1. `calc_c_stuff();`
2. `calc_b_stuff();`
3. `calc_a_stuff();`

![do-example drawio](https://user-images.githubusercontent.com/274012/236533139-33d16c77-06c0-4525-968e-11d8df0b2d99.svg)

# Transitions
If a transition occurs, no other behaviors will be checked for any state (doesn't matter if it is the `do` event).