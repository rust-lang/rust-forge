# ECS services management

Some applications running on the project's infrastructure are hosted in ECS
clusters on our AWS account. This document explains the common maintenance
procedures one should follow when operating them. Most of the actions explained
here [require AWS access][aws-access].

> **Note:** our ECS cluster is located in the Northern California
> (`us-west-1`) AWS region. Make sure it's the selected region when interacting
> with the AWS console.

## Inspecting the logs

Logs for applications hosted on ECS are stored in CloudWatch Logs, and can
be inspected in the AWS Console. [Open the console][console-access], go to
CloudWatch Logs and select the log group called `/ecs/<service-name>`. There
are two ways to inspect the logs:

* If you need to look at the application as a whole, you can get an aggregated
  view by clicking the "View all log events" button (or, on the classic
  interface, "Search Log Group").

* If you need to debug a specific instance of a container, separate log streams
  for each running task are available. The streams are named after the
  container name and the task ID.

Logs are periodically purged (retention varies based on the specific
application).

## Restarting an application

To restart an application, you can force a new deployment without actually
pushing any new code beforehand. To do so, run this command:

```console
aws ecs update-service --cluster rust-ecs-prod --service <service-name> --force-new-deployment
```

## Rolling back a deployment

To rollback a bad deployment you can run the [`aws-rollback.py`] script (stored
in the simpleinfra repository) after [logging into AWS][aws-access] and setting
`AWS_PROFILE` in the shell. The script requires the name of the ECR container
image repository as its first and only argument:

```console
./aws-rollback.py <image-repository-name>
```

The script will show the list of images available in the repository, and asks
for the image number to rollback to. Once that's inserted the script will point
the `latest` tag to the image you chose, and if an ECS service with the same
name as the repository exists that service will be restarted too.

## Deploying application changes

Each application stores its own Docker container in a [ECR repository][ecr] in
our AWS account. You can deploy changes both manually and automatically (with
GitHub Actions).

For production applications it's recommended to setup automatic deployment.

### Manual deployments

To manually deploy a local build you first need it to tag your built image
with its ECR name:

```console
docker tag <image-tag> 890664054962.dkr.ecr.us-west-1.amazonaws.com/<repository-name>:latest
```

Then you can authenticate with ECR and push it:

```console
$(aws ecr get-login --no-include-email --region us-west-1)
docker push 890664054962.dkr.ecr.us-west-1.amazonaws.com/<repository-name>:latest
```

Finally, you need to force a new deployment of the ECS service with:

```console
aws ecs update-service --cluster rust-ecs-prod --service <service-name> --force-new-deployment
```

### Automatic deployments with GitHub Actions

You can automatically deploy a Docker image built in CI to ECS using a set of
GitHub Actions. The concrete setup will depend on how the CI of your project
is configured, but it can look something like this:

```yaml
- name: Configure AWS credentials
  uses: aws-actions/configure-aws-credentials@<version>
  with:
    role-to-assume: <aws-role>
    aws-region: us-west-1

- name: Login to Amazon ECR
  id: login-ecr
  uses: aws-actions/amazon-ecr-login@<version>

- uses: docker/setup-buildx-action@<version>

- name: Build and tag the Docker image
  uses: docker/build-push-action@<version>
  env:
    REGISTRY: ${{ steps.login-ecr.outputs.registry }}
    REPOSITORY: <ecr-repo-name>
    IMAGE_TAG: latest
  with:
    context: .
    push: true
    tags: ${{ env.REGISTRY }}/${{ env.REPOSITORY }}:${{ env.IMAGE_TAG }}
    cache-from: type=gha
    cache-to: type=gha,mode=max

- name: Kick ECS to deploy new version
  shell: bash
  run: |
    aws ecs update-service --service <service> --cluster rust-ecs-prod --force-new-deployment
    # Poll every 15 seconds until a successful state has been reached. Fail after 40 failed checks.
    aws ecs wait services-stable --services <service> --cluster rust-ecs-prod
```

Be sure to replace `<aws-role>`, `<ecr-repo-name>` and `<service>`
with the correct values for your workflow. Once the workflow
changes are merged in the branch you chose for deploys, any future commits
pushed there will be deployed to the ECS cluster.

You can check out e.g. [rustc-perf](https://github.com/rust-lang/rustc-perf/blob/1d820d755f7dc5aa1ffdce7f87db9ef2be19765e/.github/workflows/deploy.yml#L15)'s config as an example.

[aws-access]: aws-access.md
[console-access]: aws-access.md#using-the-aws-console
[ecr]: https://aws.amazon.com/ecr/
[`aws-rollback.py`]: https://github.com/rust-lang/simpleinfra/blob/master/aws-rollback.py
