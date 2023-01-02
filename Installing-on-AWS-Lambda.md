# Build the Docker container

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