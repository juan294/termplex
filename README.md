# Termplex

Open a configurable tmux workspace from any terminal.

[![CI](https://github.com/juan294/termplex/actions/workflows/ci.yml/badge.svg)](https://github.com/juan294/termplex/actions/workflows/ci.yml)
[![npm version](https://img.shields.io/npm/v/termplex)](https://www.npmjs.com/package/termplex)
[![MIT license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Start your editors, Git UI, and dev server together on macOS or Linux. Pick a built-in layout or store each project’s pane commands in a `.termplex` file.

<a href="https://chapa.thecreativetoken.com/u/juan294"><img src="https://chapa.thecreativetoken.com/u/juan294/badge.svg" alt="Juan González’s Chapa impact badge" width="100%" /></a>

## Get started

Use Node.js 20 or newer. Termplex can install tmux on first launch with a supported system package manager.

```sh
npm install -g termplex
```

From your project directory, run `termplex . --layout minimal`.

To open the same project by name later, run `termplex add myapp ~/code/myapp`, then `termplex myapp`.

## Documentation

- [Commands, layouts, and project configuration](docs/user-manual.md)
- [Contributing](CONTRIBUTING.md), [security](SECURITY.md), and [changelog](CHANGELOG.md)

## License

[MIT](LICENSE)
