# nihil-todo

A tiny to-do list for the terminal, written in [Nihil](https://nihil-lang.dev).

Tasks are saved in `tasks.dat`, a fixed-width table file (one task per line),
using Nihil's built-in data models — no database, no dependencies.

## Requirements

- Nihil compiler 4.9+ (`nihil version`)
- Linux

## Run

```sh
nihil run todo.nihil        # compile to a temp file and run
# or
nihil todo.nihil && ./todo  # build a native executable
```

## Usage

```
== Nihil To-Do ==

[l]ist  [a]dd  [t]oggle  [r]emove  [q]uit > a
Title: Write the README
Added #1.

[l]ist  [a]dd  [t]oggle  [r]emove  [q]uit > l
  1. [ ] Write the README
  1 pending / 1 total
```

| Key | Action |
|-----|--------|
| `l` | list tasks |
| `a` | add a task (title up to 60 bytes) |
| `t` | mark / unmark a task as done |
| `r` | remove a task |
| `q` | quit |

## Data format

```
TASK = @[id: INT(6); done: BOOL; title: STRING(60)];
```

Each line of `tasks.dat` has exactly 67 bytes: the id right-aligned, `T`/`F`
for done, and the title left-aligned.

## License

MIT
