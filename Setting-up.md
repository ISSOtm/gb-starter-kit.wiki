## Downloading

There are a couple of options for using this repository.

- **Using GitHub's “template” functionality**:
  You can [create a new repo with this one as a template](https://github.com/new?template_name=gb-starter-kit&template_owner=ISSOtm).
  Just follow that link!
  (Or click the green button at the top-right of [the “Code” page](https://github.com/ISSOtm/gb-starter-kit).)
- **Cloning**:
  This is especially useful if you want to host your project on other platforms, such as [Codeberg] or [SourceHut].
  It requires a little caution, since this repository uses [submodules].
  1. [Clone the repo] as usual, **passing the `--recursive` flag** (e.g. `git clone https://github.com/ISSOtm/gb-starter-kit --recursive`).
  2. If you forgot to pass `--recursive` to `git clone`, you can run `git submodule update --init` at any time from within the repo.
- Do not use GitHub's “download ZIP” functionality&mdash;it will leave several directories, like `include/hardware.inc`, empty (unless you feel like filling them in manually).

## Setting up

You will need:

- [RGBDS](https://rgbds.gbdev.io/install), at least version 0.9.0;
- [Python 3](https://www.python.org/downloads);
- GNU Make, at least version 4.0(?)
  - Windows: Please install [WSL], and act as if you were using Linux from now on; or use [MSYS2]
  - macOS: The version that macOS provides by default is buggy, please install a more recent version (e.g. from [Homebrew])
  - Linux: you should already have it!

And now, you're ready to check out [how to use the project](How-to-use)!

[Codeberg]: https://codeberg.org
[SourceHut]: https://sourcehut.org
[submodules]: http://git-scm.com/docs/gitsubmodules
[clone the repo]: http://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository
[WSL]: https://learn.microsoft.com/en-us/windows/wsl/install
[MSYS2]: https://msys2.org
[Homebrew]: https://brew.sh
