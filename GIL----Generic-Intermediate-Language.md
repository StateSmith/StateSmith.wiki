To help support multiple different target languages, we are exploring using a Generic Intermediate Language GIL.

The selected state machine algorithm outputs GIL code, and then a transpiler converts GIL to the desired output language.

Right now, our GIL code is just a subset of C# so that we can use the excellent Roslyn tools. I also don't want to create another language, parser, AST...


# Function Pointers
C supports raw function pointers which are great for speed. Most other languages listed do not.

C# has delegates, but using them as a direct replacement for C function pointers results in delegates being created and then garbage collected which isn't great. We can get around this by statically creating all the necessary delegates though.

https://stackoverflow.com/questions/2082735/performance-of-calling-delegates-vs-methods
https://devblogs.microsoft.com/dotnet/understanding-the-cost-of-csharp-delegates/

Java doesn't have delegates and would require something like lambdas. Would probably want to statically create all of them like mentioned above for C#.
https://stackoverflow.com/questions/39346343/java-equivalent-of-c-sharp-delegates-queues-methods-of-various-classes-to-be-ex

## Static Lambdas/Function Objects
This might work well. Instead of having lambdas that call functions, just define it all in the lambda:
```c#
// c#
    private static readonly DelegateFunc S2_do = (MySm1 sm) => {
        // code...
    };

    private static readonly Action<MySm1> S1_do = (MySm1 sm) => {
        // code here
    };
```

```java
// java
// good info: http://www.java2s.com/Tutorials/Java/Java_Lambda/0070__Java_Functional_Interface.htm
// demo: https://onlinegdb.com/YHzPHes4Vy
class Main {
    @FunctionalInterface
    interface Func {
        public int execute(int a, int b);
    }

    public static Func a = (int a, int b) -> { return a + b; };
    public static Func b = (int a, int b) -> { return a + b; };

    public static void main(String[] args) {
        System.out.println("Hello, World! " + b.execute(4, 90));
        System.out.println("a == b " + (a == b)); // false
        System.out.println("a == a " + (a == a)); // true
    }
}
```


## Index to Functions
An alternative to using function pointers/delegates is to use function indexes something like below.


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

### Pros
* This has the benefit of also saving RAM for embedded C targets. Enum size (probably 1 byte) vs function pointer size (usually 4 bytes) multiplied by element count of `Spec1Sm_Func current_event_handlers[Spec1Sm_EventIdCount];`.
* This will work for all languages except Python (until 3.10) and Lua.
* Safer (no function pointer that can be corrupted).

### Cons
* Slower
* Less enjoyable to debug (jumps around a bit more).


## Switch Statements
Most languages support this. Python does starting at 3.10, but can use dictionaries before that. Lua doesn't and would need to use a mapping.