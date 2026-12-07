# Stable Gateway image

The stable Dockerfile is pinned to the Gateway release that was tested with a paper account: **`10.53.1b`** (IBC `3.23.0`), above IBKR's `1050.1` minimum. That exact [installer](https://github.com/UnusualAlpha/ib-gateway-docker/releases/tag/ibgateway-latest%4010.53.1b) is published in the upstream `latest` release channel, so `IB_GATEWAY_RELEASE_CHANNEL=latest` is intentional. The version pin keeps production on this tested build rather than following future releases.

Test candidate versions with the instructions in the [root README](../README.md) before changing this pin.

## Build and publish to AWS ECR

Run these commands from the repository root. They publish an immutable version tag and update the mutable `stable` tag:

```bash
docker build --tag ib_gateway-image:10.53.1b ./stable

aws ecr get-login-password --region us-east-2 | \
  docker login --username AWS --password-stdin \
  715153891427.dkr.ecr.us-east-2.amazonaws.com

docker tag ib_gateway-image:10.53.1b \
  715153891427.dkr.ecr.us-east-2.amazonaws.com/ib_gateway-image:10.53.1b
docker tag ib_gateway-image:10.53.1b \
  715153891427.dkr.ecr.us-east-2.amazonaws.com/ib_gateway-image:stable

docker push 715153891427.dkr.ecr.us-east-2.amazonaws.com/ib_gateway-image:10.53.1b
docker push 715153891427.dkr.ecr.us-east-2.amazonaws.com/ib_gateway-image:stable
```

Keep the versioned tag for traceability. The `stable` tag is a convenience alias and can change on each promotion.

## Update the Swarm service

On the Swarm manager, update the existing service to the immutable tag:

```bash
docker service update \
  --image 715153891427.dkr.ecr.us-east-2.amazonaws.com/ib_gateway-image:10.53.1b \
  --with-registry-auth \
  IBGateway-Service
```

Check rollout status with `docker service ps IBGateway-Service`. To roll back the service configuration if the new task does not work, run `docker service rollback IBGateway-Service`.

Do not use `stable/DockerBuild.sh` as a production deployment command without reviewing it: it removes and recreates the Swarm service, and its local build is not pushed to ECR before the service commands run.

## Credentials and network access

Do not commit `.env` files; they are ignored by Git. Use protected local files for manual tests and Docker Swarm secrets for production credentials where possible. See the [root README](../README.md) for the environment variables and the localhost-only VNC test workflow.

The API ports are unauthenticated and unencrypted. Publish them only to trusted networks or keep them on localhost behind a protected tunnel. Set a VNC password and restrict VNC access as well.
