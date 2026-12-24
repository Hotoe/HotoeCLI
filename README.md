# Hotoe CLI <a href="https://github.com/hotoe/main"><img src="https://raw.githubusercontent.com/hotoe/Main/main/assets/logo/pwt.png" alt="logo" height="32"></a>

Command-line tool for running and packaging Hotoe apps.

[Main repo](https://github.com/Hotoe/main)

## Install

Download `hotoe` from the [Releases page](https://github.com/hotoe/HotoeCLI/releases)
and follow the [installation guide](Installation.md).

Requires Python 3.11+ with pip

## Usage

Run this in a folder that contains `index.html`:

```sh
hotoe run
```

| Command | What it does |
|---|---|
| `hotoe run` | run the app (`-d` to enable debugging mode , `-w DIR` point to the working directory, `-s FILENAME` set main HTML file name (`index.html` by default), `-i [APP_ID]` open app inside a running engine) |
| `hotoe compile` | pack the app into `app.zip` with a `run.sh` (requires rewriting, doesn't work well in latest versions) |
| `hotoe list` | show running apps, their id and pid |
| `hotoe close APP_ID` | close an app by id (`-f` to force) |
| `hotoe update` | re-download the engine |
| `hotoe version` | show the CLI version and path to releases page |

## License

[MIT](LICENSE). Contributors are listed in [NOTICE](NOTICE).

$${\color{gray}\sim\ With\ love\ from\ Hotoe\ Team\ \sim}$$
