# linkedSTACK

A linked-list implementation of a stack (LIFO) written in C++, with a
menu-driven CLI. Written for learning purposes — it is the author's first
repository, and bugs are known to exist; help with them is welcome.

## Features

- Push, pop and display operations (modular functions)
- Menu-driven CLI (push / pop / display / exit)
- Dynamically allocated nodes — storage grows with use
- `collectGarbage()` helper frees the remaining nodes
- Two variants: `linkedSTACK.cpp` (class-based `Stack`) and
  `linkedSTACK-primitive.cpp` (plain functions)

## Quick start

On Linux, compile with g++ (the bundled `conio.h` is a small local shim
implementing `gtch()`/`clrs()` on top of iostream, so no DOS conio is
needed):

```bash
git clone https://github.com/nkitan/linkedSTACK
cd linkedSTACK
g++ linkedSTACK.cpp -o linkedSTACK
./linkedSTACK
```

The primitive variant builds the same way from its own file (compile one
at a time — each defines its own `main`):

```bash
g++ linkedSTACK-primitive.cpp -o linkedSTACK-primitive
./linkedSTACK-primitive
```

On Windows, compile and run with your favourite compiler/IDE (keep
`conio.h` next to the `.cpp` file).

## Usage

The program shows a menu:

```
1.PUSH
2.POP
3.DISPLAY
4.EXIT
ENTER CHOICE:
```

- `1` (PUSH): enter the information to push onto the stack.
- `2` (POP): removes the top element and prints `POPPED- <value>`
  (popping an empty stack prints an error).
- `3` (DISPLAY): prints the stack contents from the top.
- `4` (EXIT): asks `[-] EXIT? (Y/N)` before quitting.

## Project structure

```
linkedSTACK.cpp           # Class-based stack + menu CLI (main program)
linkedSTACK-primitive.cpp # Function-based variant of the same program
conio.h                   # Local gtch()/clrs() shim used by both
```

## Development

```bash
g++ -std=c++17 -Wall -Wextra -o linkedSTACK linkedSTACK.cpp
./linkedSTACK
```

## Disclaimer

This is for learning purposes; the author knows it has bugs — help fixing
them is welcome. It is also the author's first repository.

## License

MIT — see [LICENSE](LICENSE).
