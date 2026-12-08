<p align="center"><img src="logo.svg" alt="AtomDance" width="160"></p>

# AtomDance

AtomDance draws neutral-atom quantum computing scenes: traps, atoms, tweezers,
AODs, zones and gates, animated along a schedule. It is a renderer, not a
simulator: your code says what happens, and AtomDance draws it, live in a
window, offscreen to PNG or video, or as SVG.

This repository is the project's home page and its issue tracker. The code
lives in one repository per language.

## Packages

| Language | Repository | Install |
|----------|------------|---------|
| Rust | [atomdance-rs](https://github.com/qperfect-io/atomdance-rs) | `cargo add atomdance` |
| Python | [atomdance-python](https://github.com/qperfect-io/atomdance-python) | `pip install atomdance` |
| JavaScript (browser) | [atomdance-web](https://github.com/qperfect-io/atomdance-web) | `npm install @qperfect/atomdance` |

Two players open saved scene files (`.adm`), from
[atomdance-utils](https://github.com/qperfect-io/atomdance-utils):

| Player | Install |
|--------|---------|
| Native window, with PNG, SVG and MP4 export | `cargo install atomdance-player` |
| In the browser | `npm install @qperfect/atomdance-player` |

## Issues and questions

Report bugs and ask for features in the
[issues](https://github.com/qperfect-io/atomdance/issues) of this repository,
whichever package they concern. Security issues go through the
[security policy](SECURITY.md) instead.

## Citing

If you use AtomDance in your work, please cite it. GitHub's "Cite this
repository" button gives the reference from [CITATION.cff](CITATION.cff).

## License

AtomDance is developed by [QPerfect](https://qperfect.io) and released under
the [Apache License 2.0](LICENSE).
