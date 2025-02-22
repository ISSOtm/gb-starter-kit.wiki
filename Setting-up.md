## Downloading

There are a couple of options for using this repository.

- **Using GitHub's “template” functionality**: You can simply [create a new repo with this one as a template](https://github.com/new?template_name=gb-starter-kit&template_owner=ISSOtm). Just follow that link! (Or click the green button at the top-right of [the “Code” page](https://github.com/ISSOtm/gb-starter-kit).)
- **Cloning**: This is especially useful if you want to host your project on other platforms, such as [Codeberg] or [SourceHut].
  It requires a little caution, since this repository uses [submodules].
  1. [Clone the repo] as usual, **passing the `--recursive` flag** (e.g. `git clone https://github.com/ISSOtm/gb-starter-kit --recursive`).
  2. If you forgot to pass `--recursive` to `git clone`, you can run `git submodule update --init` at any time from within the repo.
- Do not use GitHub's “download ZIP” functionality&mdash;it will leave the `src/include/hardware.inc` and `src/include/rgbds-structs` directories empty (unless you feel like filling them in manually).

## Setting up

You will need:
- [RGBDS](https://rgbds.gbdev.io/install), at least version 0.9.0;
- [Python 3](https://www.python.org/downloads);
- GNU Make, at least version 4.0(?)

And now, you're ready check out [how to use the project](How-to-use)!

[Codeberg]: https://codeberg.org
[SourceHut]: https://sourcehut.org
[submodules]: https://git-scm.com/docs/gitsubmodules
[clone the repo]: https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository
