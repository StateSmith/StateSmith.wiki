Languages to support soon:
1. C99 (C++ too although not idiomatic)
1. C#
1. js (web would be really helpful)
1. Java (android)
1. TypeScript
1. python 3

Other's to support:
1. go
1. rust
1. php
1. C++ idiomatic
1. C89 (old kernel code)

The current planned approach is to split the code generation step into 2 steps:
1. SmcAlgo - A state machine coding algorithm. Generates state machine code in a Generic Intermediate Language (GIL). Different algorithms will be developed to prioritize different things (balanced, speed, ram usage, code size...).
1. GilToCode - Different classes will be created to translate GIL to different output languages (GilToC99, GilToCs, GilToJs, GilToJava).

At least that's the plan. It's going to be tricky...

## Function Pointers
C supports raw function pointers which are great for speed. Most other languages listed do not.

C# has delegates, but using them as a direct replacement for C function pointers results in delegates being created and then garbage collected which isn't great. We can get around this by statically creating all the necessary delegates though.

https://stackoverflow.com/questions/2082735/performance-of-calling-delegates-vs-methods
https://devblogs.microsoft.com/dotnet/understanding-the-cost-of-csharp-delegates/

Java doesn't have delegates and would require something like lambdas. Would probably want to statically create all of them like mentioned above for C#.
https://stackoverflow.com/questions/39346343/java-equivalent-of-c-sharp-delegates-queues-methods-of-various-classes-to-be-ex

## Index to Functions
An alternative to using function pointers which may require garbage collection is to use function indexes and something like below:

```c
// C99. func_id would probably be an enum actually.
void execute_func_id(Spec1Sm* self, int func_id)
{
    switch (func_id)
    {
        default:
        case 0: break;
        case 1: S11_ev1(self); return;
        case 2: T11_ev2(self); return;
    }
}
```

This has the benefit of also saving RAM for embedded C targets. Enum size (probably 1 byte) vs function pointer size (usually 4 bytes) multiplied by element count of `Spec1Sm_Func current_event_handlers[Spec1Sm_EventIdCount];`.

Down side is that python doesn't support switch statements until something like python 3.10.