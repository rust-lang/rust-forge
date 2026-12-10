# Trusted Publishing

[Crates.io Trusted Publishing] lets a GitHub Actions workflow publish a crate
without storing a long-lived crates.io API token in GitHub Actions secrets.

We use Trusted Publishing to publish all official Rust Project crates.
These crates are owned by the [`rust-lang-owner`][rust-lang-owner] account.
If you want to yank or unyank Rust Project crates, see [Crate yanking](../../triagebot/crate-yanking.md).

This page explains how to add a new Rust Project crate and
configure Trusted Publishing in Rust Project
repositories using the [`rust-lang/team`] repository. It also describes the
most common publishing patterns.

<div class="warning">

If your repository is not hosted under a Rust GitHub organization, you can't
configure Trusted Publishing through the `rust-lang/team` repository. Follow
the instructions in the [crates.io Trusted Publishing] documentation instead.

</div>

[rust-lang-owner]: https://crates.io/users/rust-lang-owner

## 1. Publish a first version of the crate

Due to technical limitations, the creation (first publish) of a crate cannot be
performed via Trusted Publishing at this moment. You thus first have to publish
the crate manually via your crates.io account.

## 2. Set crate ownership

After the crate is published, invite the [rust-lang-owner] account to own it.

You can do that either using `cargo owner --add rust-lang-owner` or manually
through the crates.io website.

## 3. Configure the team repository

Add the crate to a `[[crates-io]]` section of the
[repository TOML file](https://github.com/rust-lang/team/tree/main/repos) from
where will the crate be published.

If there is no such section, then create it, as described in the
[crates.io crate management docs](https://github.com/rust-lang/team/blob/main/docs/toml-schema.md#cratesio-crate-management).

Make sure the environment referenced by `publish-environment` is also defined.
For example:

```toml
[environments.publish]
branches = ["main"]

[[crates-io]]
publish-environment = "publish"
...
```

### Environment rules

The environment rules should match the event that triggers the publish
GitHub Actions workflow.

For example, if the publish is triggered by:

```yaml
on:
  push:
    tags: ["v*"]
```

then the environment should allow the workflow to run on the same tags pushes:

```toml
[environments.publish]
tags = ["v*"]
```

## 4. Write the GitHub Actions workflow

Every workflow that publishes to crates.io through Trusted Publishing needs:

- a job with `environment: <publish-environment>`;
- `permissions: id-token: write` on that job, so GitHub can issue an OIDC token;
- a workflow file whose name matches `publish-workflow` in `rust-lang/team`.

You can use one of the following approaches to publish your crate with GitHub
Actions.

### 4a. Publish using cargo

Use this approach if you want to use the [crates-io-auth-action] and run
`cargo publish` directly in the workflow.

See the "GitHub Actions Setup" section of the
[crates.io Trusted Publishing] documentation for more details on how to set up
the workflow and use the action.

<div class="warning">

The `environment` field of the job is mandatory for Rust Project crates, and it
needs to match the `publish-environment` field in the `rust-lang/team`
repository.

For example:

```yaml
jobs:
  publish:
    environment: publish
    ...
```

</div>

You can find examples of this approach in Rust Project repositories by using
[this GitHub search](https://github.com/search?q=org%3Arust-lang+AND+%28path%3A*.yml+OR+path%3A*.yaml%29++rust-lang%2Fcrates-io-auth-action%40&type=code).

```yaml
on:
  push:
    tags: ["v*"]

jobs:
  publish:
    runs-on: ubuntu-latest

```

Note that you can trigger this workflow from other GitHub events, such as:

* on release:
  ```yaml
  on:
    release:
      types: [created]
  ```
* manually with workflow dispatch:
  ```yaml
  on:
    workflow_dispatch:
  ```

### 4b. release-plz from the default branch

If you want more automation, instead of running `cargo publish` directly in the
workflow, check out [release-plz].

You can find examples of `release-plz` in Rust Project repositories by using
[this GitHub search](https://github.com/search?q=org%3Arust-lang+AND+%28path%3A*.yml+OR+path%3A*.yaml%29++release-plz%2Faction%40&type=code).

### 5. Wait for the team PR to be merged

Once the `team` pull request that you opened in step 3 is merged, the `rust-lang-owner`
invite will be automatically accepted, and your crate will be managed by Trusted Publishing
from now on.

Note that you will not be an owner of the crate on crates.io, the crate will be owned only by
`rust-lang-owner`. If you want to yank or unyank the crate, see [Crate yanking](../../triagebot/crate-yanking.md).

<div class="warning">
Crates.io ownership invites only last for 30 days. Make sure that the `team` PR is merged within
30 days of you inviting the `rust-lang-owner` account. Otherwise you will have to invite it again.
</div>

[crates.io Trusted Publishing]: https://crates.io/docs/trusted-publishing
[release-plz]: https://release-plz.ieni.dev/
[crates-io-auth-action]: https://github.com/rust-lang/crates-io-auth-action
[`rust-lang/team`]: https://github.com/rust-lang/team
