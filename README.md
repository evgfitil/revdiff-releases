# revdiff (arc fork) — binary distribution

Prebuilt binaries for a fork of [umputun/revdiff](https://github.com/umputun/revdiff) that adds support for the `arc`
VCS. The source is maintained in a separate repository; this one hosts only the compiled binaries so `revdiff` can be
installed without access to the source.

`revdiff` is a TUI for reviewing diffs, files, and documents with inline annotations — works with git, hg, jj, and arc.

## Install

### Homebrew (macOS / Linux)

```sh
brew install evgfitil/tap/revdiff
```

### Direct download

Download the archive for your platform from the [latest release](../../releases/latest) (`darwin` / `linux`,
`amd64` / `arm64`), or the `.deb` / `.rpm` package on Linux, and put `revdiff` on your `PATH`.

Verify the build:

```sh
revdiff --version
```

## Relationship to upstream

This is a fork of `umputun/revdiff` (MIT). The only addition over upstream is the `arc` VCS backend; everything else
tracks upstream. For the original project, documentation, and issues, see
[umputun/revdiff](https://github.com/umputun/revdiff) and <https://revdiff.com>.

## License

MIT. Copyright © 2026 Umputun; the `arc` backend and fork distribution changes © 2026 Evgenii Akhmetzianov. The full
license text is bundled in each release archive.
