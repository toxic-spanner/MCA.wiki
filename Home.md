Minecraft Assembly Language, or MCA, is a macro language similar to Assembly that 'compiles' or 'assembles' down to command-block commands and simple circuitry.

*Hello World* example (creates a button and command block, pressing the button will say "Hello, World!")

```mca
say_hello = /say Hello, World!;
.position(say_hello, out x, out y, out z);
/placeblock {x - 1} {y} {z} stone_button
```