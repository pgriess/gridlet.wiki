# Design

This is implemented in JavaScript by APIs that have browser-native equivalents (e.g. we use a polyfill to provide `DOMParser` to Node). The idea is that it should be possible to run this as a PWA. Does this actually matter? Probably not, but it's a fun thought experiment.

# Install pre-requisites

Install [direnv](https://direnv.net/).

Install [nvm](https://github.com/nvm-sh/nvm).

Install NodeJS via `nvm`. Do this from the repository clone, as it will read the `.nvmrc` file there.

```
nvm install
```

Install JavaScript dependencies

```
npm i
```

Install the package itself

```
npm link .
```


# Running

Assuming you have run `npm link .` above and have `node_modules/.bin` in your `$PATH`, the `gridlet` executable should be available to you.

```
usage: gridlet [-h] [-n] [-q] [-v] [--enphase_password <password>] [--enphase_user <user>]

The command line interface to Gridlet.

optional arguments:
  -h, --help            show this help message and exit
  -n                    dry-run only; do not take any action
  -q                    silence all logging regardless of verbosity
  -v                    increase logging verbosity; can be used multiple times
  --enphase_password <password>
                        Enphase password
  --enphase_user <user>
                        Enphase user name

To facilitate ease of debugging (e.g. using an IDE), all options are configurable using
environment variables. See the source code for definitions of what these are and the format
that their values should be in.
```

You may want to set `$ENPHASE_USER` and `$ENPHASE_PASSWORD` rather than specifying them as CLI arguments every invocation. The `.envrc.local` file is read by `direnv` for exactly this purpose.

# Debugging

## Debugging with Charles

Set up Charles in Reverse Proxy mode (Proxy -> Reverse Proxies) and add a mapping to `enlighten.enphaseenergy.com:443`.

Override `ENPHASE_BASE_URL` in `enphase.js` to the Charles URL, e.g. https://localhost:54532

Run with the `NODE_TLS_REJECT_UNAUTHORIZED=0` environment variable set, which will disable TLS validation

# Testing

## Unit tests

Unit tests can be run using `npm test`.

Tests can also be run (and debugged!) from VS Code using the "Mocha tests" launch target.

## Integration tests

Integration tests run as part of unit tests via `npm test`.

There is only one such test now, but it runs all of the engine code by building out fake a Enphase service for it to talk to, which runs in a Docker container. See test set up and tear down for how this is managed.