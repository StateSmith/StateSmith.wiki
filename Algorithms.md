StateSmith can support multiple code generation algorithm strategies so that you can choose the one that best suits your design.

# [AlgoFlattened1 - TODO](https://github.com/StateSmith/StateSmith/issues/116)
The idea here is that we transform the state machine graph to flatten the nesting of states (hierarchy).

This would be great for small designs, but awful for large deeply nested designs.

Pros:
* faster execution
* a bit simpler to follow
* useful for FPGA targets

Cons:
* duplicates code (terrible for large diagrams)
* can't set a breakpoint in parent behavior as it is duplicated for all its descendants.

---

# ✅ [AlgoBalanced1](https://github.com/StateSmith/StateSmith/tree/main/src/StateSmith/Output/Algos/Balanced1)
The current Balanced1 algorithm tries to balance the following:
* performance - function/method pointers are quick. Also, events are only dispatched to states that are interested in them. This also helps with debugging.
* easy to understand - the generated code explains what is happening and why.
* good debugging - some older algorithms made it very annoying to debug Hierarchical State Machines (HSMs). A single event would be dispatched to each and every state in the active hierarchy even if none of them cared about the event. The Balanced1 approach only dispatches events to states that care about them.
* can handle large designs - it can handle hundreds of states with deep nesting efficiently.
* low RAM usage - it could be lower, but it isn't bad. More on this below.
* low code size

## RAM usage
Each state machine instance has a few pointers and an array of pointers the size of the event count. In my personal experience, state machines that have lots of instances generally don't have many events so the cost is small, but that might not be the case for everything. One example is the button debouncing state machine that I use 4 of for the laser tag demo. It only listens to a single event so the multiplied cost by event count is negligible.

## Potential Alternative - Const Event Handler Table
Instead of dynamically updating the event handler array upon entry/exit, we could have a const event handler table.

I initially had used const state handlers for each state so that they didn't have to be in RAM, but realized that this wouldn't work as desired for AVR/Arduino. It works great for my STM32 work though. The AVR can't put data in flash with just a regular const. It needs special access and use of [PROGMEM](https://www.nongnu.org/avr-libc/user-manual/pgmspace.html). This is a pain, but can be implemented in the future. That said, I'm not sure what the speed cost would be for accessing flash as data.

Given the AVR/Arduino limitation, using regular const arrays would eat way more memory. Multiply the event count by the state count by pointer size. The laser tag example has `29 states` and `8 events`. `29 * 8 * sizeof(int*) == 464`. That's way too much. The current Balanced1 code gen uses only `8 * sizeof(int*) == 16` which isn't bad.

Pros:
* faster (no updating in entry/exit), just simple assignment.
* less RAM on some platforms

Cons:
* WAY more RAM on some platforms.

We may make a user setting to enable this.