# launchd

The following instructions assume that you have created the launch agent file at `/path/to/gridlet.plist`

## Building

### Install dependencies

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

### Install the agent

```console
launchctl bootstrap /path/to/gridlet.plist
```

### Uninstall the agent

```console
launchctl bootout /path/to/gridlet.plist
```

### Enable the agent

```console
launchctl enable gui/$UID/in.std.gridlet
```

### Disable the agent

```console
launchctl diasble gui/$UID/in.std.gridlet
```

## Launch agent file

Create an XML plist file like the following

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>in.std.gridlet</string>

    <key>ProgramArguments</key>
    <array>
        <string>$HOME/.nvm/versions/node/v16.16.0/bin/node</string>
        <string>$GRIDLET_ROOT/src/cli.js</string>
        <string>-u</string>
        <string>$ENPHASE_USER</string>
        <string>-p</string>
        <string>$ENPHASE_PASSWORD</string>
        <string>-vvv</string>
    </array>

    <key>StartCalendarInterval</key>
    <dict>
        <key>Minute</key>
        <integer>0</integer>
    </dict>

    <key>StandardOutPath</key>
    <string>$HOME/Library/Logs/gridlet.log</string>
    <key>StandardErrorPath</key>
    <string>$HOME/Library/Logs/gridlet.err</string>
</dict>
</plist>
```

Replace `$HOME` with your home directory, `$ENPHASE_*` with your Enphase credentials, and `$GRIDLET_ROOT` with the path where you cloned the Gridlet repository.

# Docker

Build a Docker conatainer as follows, passing the `ENPHASE_USERNAME` and `ENPHASE_PASSWORD` Docker arguments on the commandline.

```console
docker image build \
  --tag gridlet_local:latest \
  --build-arg ENPHASE_USERNAME=$ENPHASE_USERNAME \
  --build-arg=ENPHASE_PASSWORD=$ENPHASE_PASSWORD \
  -f docker/local/Dockerfile \
  .
```

Note that we're overriding the `Dockerfile` so that we can have the root of the directory as our context.

Run Docker container, e.g.

```console
docker container create --name=gridlet_local gridlet_local:latest
docker container start gridlet_local
```