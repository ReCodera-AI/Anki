# Anki by ReCodera-AI

An independently maintained, unofficial fork of [Anki Desktop](https://github.com/ankitects/anki) with two enhancements for working in the card Browser: language-aware sorting and control over which side a preview opens on.

[Download the fork](https://github.com/ReCodera-AI/Anki/releases/latest) · [Browse releases](https://github.com/ReCodera-AI/Anki/releases) · [Official Anki](https://apps.ankiweb.net/)

> This repository and its downloads represent ReCodera-AI's fork. The enhancements below are specific to this fork. The upstream Anki project maintains and publishes the official application.

## Fork enhancements

| Enhancement | What it does |
| --- | --- |
| **Language-aware Browser sorting** | Orders the Sort Field using language-specific collation rules, including for languages such as Russian. Choose from **Automatic**, **Manual**, and **Browser** modes. |
| **Card preview side selection** | Choose whether a card opens on its question or answer side when previewing it in the Browser. |

## Download and install

Open the [latest ReCodera-AI release](https://github.com/ReCodera-AI/Anki/releases/latest) and download the Windows EXE from **Assets**. The release notes describe the upstream changes included in each build and the features carried by this fork. A SHA-256 checksum is provided with the installer.

## Development

The project uses Anki's desktop architecture: a Qt interface and Python libraries backed by Rust, with a Svelte and TypeScript frontend. See the [development setup](docs/development.md), [contributing guide](docs/contributing.md), and [repository workflow](AGENTS.md) to get started.

## Credits and license

Anki is developed by the [upstream Anki project](https://github.com/ankitects/anki) and its [contributors](CONTRIBUTORS). ReCodera-AI maintains the fork-specific enhancements. The source is available under the [GNU Affero General Public License, version 3 or later](LICENSE).
