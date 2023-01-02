# Build the Docker container

Build a Docker conatainer as follows, passing the `ENPHASE_USERNAME` and `ENPHASE_PASSWORD` Docker arguments on the commandline.

```console
docker image build \
  --tag gridlet_lambda:latest \
  --build-arg ENPHASE_USERNAME=$ENPHASE_USERNAME \
  --build-arg=ENPHASE_PASSWORD=$ENPHASE_PASSWORD \
  .
```