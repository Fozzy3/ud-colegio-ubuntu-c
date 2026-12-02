<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="Colegio Ubuntu: Console app that registers and counts students by level"></p>

A console program in C for a school case, Colegio Ubuntu, that registers students and counts them by level. It was written in May 2021 in Code::Blocks as coursework at Universidad Distrital Francisco José de Caldas. The assignment asked for counters, accumulators and arrays, and did not allow `struct`.

> **Status:** finished in 2021. Kept as an archive; not maintained.

## What it does

- Menu with four options: register students, list students, show totals, exit.
- Asks how many students to enter, then each one's name, ID number and level: primary (*Primaria*), middle (*Básica Media*) or upper (*Básica Superior*).
- Checks that names have letters only, IDs have digits only and the level is 1, 2 or 3.
- Lists all registered students in a table.
- Shows the total, the count per level and the percentage of each level.

## Stack

C · Code::Blocks · no external libraries

## Run it

Untested since 2021. Windows only: the code uses `conio.h` and `system("cls")`.

- Open either `.c` file in Code::Blocks and run it, or
- run the committed build: `Codigo sin Comentarios/Sin comentarios.exe`.

The [user manual](Manual%20de%20usuario.pdf) (Spanish) walks through each menu option.

## Structure

```
Codigo sin Comentarios/   source, object file and .exe
Codigo Comentariado/      same program with explanatory comments
Manual de usuario.pdf     user manual (Spanish)
```

## Credits

Carlos Mora.
