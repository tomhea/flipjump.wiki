## Welcome to the [FlipJump](https://esolangs.org/wiki/FlipJump) wiki-redirection page!

> Best documentation can be found on [FlipJump Docs](fjdocs.tomhe.app) and the [esolangs/FlipJump page](https://esolangs.org/wiki/FlipJump).
>
> Learn to write FlipJump programs on the [Learn Flipjump](https://github.com/tomhea/flip-jump/wiki/Learn-FlipJump) page.

The wiki page contains everything you need to know about the language, thing you need to know to understand the language, standard library, and even to program in it.  
The wiki contains some code examples with explanations.

### Long story short..

[FlipJump](https://esolangs.org/wiki/FlipJump) is a 1-instruction language, intending to be the simplest / most-primitive [OISC](https://esolangs.org/wiki/OISC).  
It successfully shows that you need practically nothing to do anything ([standard library](https://esolangs.org/wiki/FlipJump#The_Standard_Library), [example programs](https://esolangs.org/wiki/FlipJump#The_FlipJump_Power)).

As the name implies - It Flips a bit, then Jumps (unconditionally). The fj op has 2 operands:
```c
a;b
```
a and b are both addresses of bits, and it is equivalent to:
```c
not *a; jump b
```
**Have fun exploring its power!**