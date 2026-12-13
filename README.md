# scoop-loghorn

[![Tests](https://github.com/jimbeveridge/scoop-loghorn/actions/workflows/ci.yml/badge.svg)](https://github.com/jimbeveridge/scoop-loghorn/actions/workflows/ci.yml) [![Excavator](https://github.com/jimbeveridge/scoop-loghorn/actions/workflows/excavator.yml/badge.svg)](https://github.com/jimbeveridge/scoop-loghorn/actions/workflows/excavator.yml)

A [Scoop](https://scoop.sh) bucket for [loghorn](https://github.com/jimbeveridge/loghorn),
production-grade observability for your local dev loop.

```pwsh
scoop bucket add loghorn https://github.com/jimbeveridge/scoop-loghorn
scoop install loghorn
loghorn service install   # optional: start loghorn serve at every login
```

Scoop won't update or uninstall loghorn while serve runs: run `loghorn service stop`
first. An update starts serve again if the service is installed, and uninstall removes
the service's login entry.

`bucket/loghorn.json` is kept up to date by the Excavator workflow, which checks
loghorn's GitHub releases every four hours. Its source is
[`packaging/scoop/loghorn.json`](https://github.com/jimbeveridge/loghorn/blob/main/packaging/scoop/loghorn.json)
in the loghorn repository; change the manifest there and copy it here.
