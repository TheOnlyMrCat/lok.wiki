C is not the best language to compare Lok with. The syntax is very different, Lok is more high-level, and the language itself is very dated. I will actually be comparing Lok with C++, despite this being a guide 'from C'.

## Entry points

### C

C has only one entry point: a function returning `int`, optionally taking two parameters: an `int`, and a `const char*[]`.

```c
int main(int argc, const char *argv[]);
```

Along with this, it also has other special properties, such as:
* It is forbidden to call `main()` in the program, and its address cannot be taken
* Its name in the global namespace is reserved

### Lok

In Lok, the entry point is not a function. It is instead a series of special declarations run in sequence of their declared number.

```lok
run 0 () => ;
run 1 (args: string[]) >=> {}
run () >=> {}
```

Multiple `run` blocks with the same number are accepted, however, the order they are executed in is unspecified. There can be only one numberless `run` block.