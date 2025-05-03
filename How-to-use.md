
## Important files

- Edit `project.mk` to customize most things specific to the project (like the game name, file name and extension, etc.).
[Detailed documentation of that file is available](https://eldred.fr/gb-starter-kit/build-system.pdf#subsection.3.1).

- After global initialisation (in `src/lib/header.asm`), execution will start at `Intro` in `src/intro.asm`.
  Add your code there!

## Building

Simply open you favorite command prompt / terminal, place yourself in the directory the Makefile is located in, and run the command `make`.
This should create the output in the `bin` directory.

Pass the `-s` flag to `make` if it spews too much output for your tastes.
Pass the `-j <N>` flag to `make` to build more things in parallel, replacing `<N>` with however many things you want to build in parallel; your number of (logical) CPU cores is often a good pick (so, `-j 8` for me), run the command `nproc` to obtain it.

> [!TIP]
> - If you get errors that you don't understand, try running `make clean`.
> - If that gives the same error, try deleting the `assets` directory.
> - If that still doesn't work, try deleting the `bin` and `obj` directories as well.
> - If that still doesn't work, feel free to ask for help.
