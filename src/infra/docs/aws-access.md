# AWS access for team members

Selected members of the Rust Team have access to the AWS accounts of the
project. This includes both members of the Infrastructure Team and members of
teams with services hosted on AWS.

This document explains how to access our AWS accounts, and how to interact with
them. If you're an infrastructure team member and you need to set up or revoke
access for another person, read the ["AWS access
management"](./aws-access-management.md) page.

Access AWS via AWS SSO ([IAM Identity Center][identity-center]).
It works for both the console and the CLI, it requires 2-factor authentication
when you sign in, and it doesn't store long-lived credentials on your machine.

## Using the AWS console

The AWS console provides a visual interface to most of the resources in our AWS
accounts.

<center>

[Sign in to the AWS access portal.][sso-portal]

</center>

## Using the AWS CLI

The [AWS CLI](https://aws.amazon.com/cli/) allows you to interact with our AWS
accounts from a terminal or a script. Follow Amazon's documentation to [install
it][awscli-install].

### Configuring AWS SSO

Run `aws configure sso` for each account you want to use.
If you use Terragrunt, follow the [simpleinfra Terragrunt docs][terragrunt-docs].

Check out [Amazon's documentation][awscli-sso] for more info.

### Logging in

Before using the AWS CLI, log in with:

```console
aws sso login --profile <profile>
```

To use a profile, pass `--profile <profile>` to the AWS CLI commands, or set the
`AWS_PROFILE` environment variable:

```console
export AWS_PROFILE=<profile>
```

### Setting up your IAM user after receiving the credentials

The first thing you need to do after receiving your credentials is changing the
password and enabling 2-factor authentication: until you do these things,
access will be restricted automatically to just the permissions needed to
configure 2FA.

[Sign into the console][console-login] with the temporary credentials given to
you by the infrastructure team member who created the user. You'll be prompted
to change the temporary password: change it and log in again. Then, go to the
"My Security Credentials" page, located in the dropdown at the top:

![Location of the "My Security Credentials" page](aws-security-credentials.png)

Scroll down and click the "Assign MFA device" button, and configure your 2FA
method following our [MFA policy]. Once you're done, log out of the console and
log in again to gain access to the resources you're authorized to use.

[awscli-install]: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
[awscli-sso]: https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html
[console-login]: https://rust-lang.signin.aws.amazon.com/console
[identity-center]: https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html
[MFA policy]: ../policies/mfa-critical-systems.md
[sso-portal]: https://rust-lang.awsapps.com/start
[terragrunt-docs]: https://github.com/rust-lang/simpleinfra/blob/master/terragrunt/README.md
