
[pulumi and its competitors](https://www.pulumi.com/docs/concepts/vs/)
- you can run fast, in-memory (offline) unit tests that mock external calls to cloud providers, whereas with CDK, you’re only able to run assertions against the rendered CloudFormation template synthesized by the CDK app.

# Project
- There is no project level common config entries, but stack level. To set reusable config entries, see field `template` in project yaml file. 
- [Hierarchy management](https://www.pulumi.com/docs/guides/organizing-projects-stacks/)

# Docs
- [Registry Docs](https://www.pulumi.com/registry/packages/oci/api-docs/)
- [Pulumi.yaml: The Project File](https://www.pulumi.com/docs/reference/pulumi-yaml/)


# links
- [My pulumi stacks (private)](https://github.com/davidkhala/pulumi-stacks)