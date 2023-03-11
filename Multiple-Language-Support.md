Languages to support soon:
1. ✅ C99 (C++ too although not idiomatic)
1. ✅ C#
1. js (web would be really helpful)
1. Java (android)
1. TypeScript
1. python 3
1. verilog

Other's to support:
1. go
1. rust
1. php
1. C++ idiomatic
1. Lua
1. C89 (for old Linux kernel code)

The current planned approach is to split the code generation (SmCodeGen) step into 2 steps:
1. SmcAlgo - A state machine coding algorithm. Generates state machine code in a Generic Intermediate Language (GIL). Different algorithms will be developed to prioritize different things (balanced, speed, ram usage, code size...). It may choose to use function pointers, or switch statements...
1. GilToCode - Different classes will translate GIL to different output languages (GilToC99, GilToCs, GilToJs, GilToJava).

At least that's the plan. It's going to be tricky...

We can also have specialized code generators that only work for particular languages. I'd like to limit these though as it increases the maintenance effort.

https://github.com/StateSmith/StateSmith/wiki/GIL----Generic-Intermediate-Language