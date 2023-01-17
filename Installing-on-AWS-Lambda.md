# Build Docker image
Build a Docker conatainer as follows, passing the `ENPHASE_USERNAME` and `ENPHASE_PASSWORD` Docker arguments on the commandline.

```console
docker image build --tag gridlet_lambda:latest -f docker/lambda/Dockerfile .
```

Note that we're overriding the `Dockerfile` so that we can have the root of the directory as our context.

# Run Docker container locally
```console
docker container create \
    --name gridlet_lambda \
    -p 9090:8080 \
    -e GRIDLET_ENPHASE_USER=<user> \
    -e GRIDLET_ENPHASE_PASSWORD=<password> \
    -e GRIDLET_TOMORROW_API_KEY=<key> \
    -e GRIDLET_TOMORROW_LOCATION=123.456,123.456 \
    gridlet_lambda:latest
docker container start gridlet_lambda
```

You can now interact with this

```console
curl -vs 'http://localhost:9090/2015-03-31/functions/function/invocations' -d {}
```

# Run Docker container on AWS Lambda
## Deploy container
See [Creating Lambda container images](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html).

> In the following commands, replace 123456789012 with your AWS account ID and set the region value to the region where you want to create the Amazon ECR repository.

```console
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin 726825783472.dkr.ecr.us-east-1.amazonaws.com    
docker tag gridlet_lambda:latest 726825783472.dkr.ecr.us-east-1.amazonaws.com/gridlet:latest
docker push 726825783472.dkr.ecr.us-east-1.amazonaws.com/gridlet:latest
aws lambda update-function-code --function-name=Gridlet \
  --image-uri=726825783472.dkr.ecr.us-east-1.amazonaws.com/gridlet:latest
```

## Schedule container executions
Use a [scheduled CloudWatch event](https://docs.aws.amazon.com/AmazonCloudWatch/latest/events/ScheduledEvents.html) to trigger the lambda periodically.

## Disabling execution
Execution can be disabled using the [AWS Lambda Console](https://us-east-1.console.aws.amazon.com/lambda/home) to throttle execution. It can be re-enabled by removing the throttle. Do this by setting concurrency back to unlimited.