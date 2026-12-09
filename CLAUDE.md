# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **CloudFormation nested stack template repository**. It provides a single template that creates an Amazon VPC with DNS support and hostnames enabled, plus an optional Internet Gateway. The template is designed to be uploaded to S3 and referenced from parent stacks via `TemplateURL`.

**Key characteristics:**

- One nested template: `cloudformation/template.yaml`
- VPC CIDR, name prefix, environment, and CI suffix are all parameterized
- DNS support and DNS hostnames enabled by default (toggle with `EnableDnsHostnames`)
- Internet Gateway is optional (toggle with `EnableInternetGateway`) to support isolated VPCs
- Name and `Environment` tags applied to every resource
- CI validates and deploys the stack through a reusable workflow on a GitHub `ci` environment, using AWS OIDC

## Project Structure

```text
cloudformation/
├── template.yaml                  # Nested template: VPC and optional Internet Gateway
├── parameters.json                # Parameter values used by CI (Environment, VpcNameTag, CiSuffix)
└── stack-config.json              # Stack name, template path, and parameter file path for CI

.env/
└── environments.yaml              # Environment-to-AWS-config mapping (ci, devl) and regions (us-east-1)

.github/workflows/
├── ci.yaml                        # Manual CI build via reusable workflow; changelog and release on main
├── create-branch.yaml             # Auto-create CFN feature branches when an issue is assigned
├── notify.yaml                    # Slack notification on PR and issue opened
├── setup-environments.yaml        # Manual workflow that sets up AWS environments
├── claude.yaml                    # Claude Code responds to @claude mentions
└── claude-code-review.yaml        # Claude Code review on pull requests

.claude/
└── .skills/                       # Project skills (contribution, GitHub CI workflow, package.json, README)

.devcontainer/
└── devcontainer.json              # Dev container: Node.js 20 feature and GitHub Copilot extension

.github/                           # CODEOWNERS, issue and PR templates, dependabot config
CHANGELOG.md                       # Generated changelog
CONTRIBUTING.md                    # Contribution guidelines
README.md                          # Template documentation and usage examples
```

There is no `package.json`, npm dependency, or semantic-release configuration in the current tree. Do not add npm-based tooling unless the user asks for it.

## Template Behavior

### `cloudformation/template.yaml`

**Parameters:**

| Parameter | Default | Constraint | Purpose |
| --- | --- | --- | --- |
| `Environment` | `devl` | `devl`, `test`, `prod` | Applied as the `Environment` tag on all resources |
| `VpcNameTag` | none (required) | Starts with a letter; letters, digits, hyphens | Name prefix for the VPC and related resources |
| `CiSuffix` | `''` | Letters, digits, hyphens; may be empty | Optional suffix appended to Name tags |
| `VPCCidrBlock` | `10.0.0.0/16` | IPv4 CIDR format (regex only, not a range check) | CIDR block for the VPC |
| `EnableDnsHostnames` | `'true'` | `'true'` or `'false'` | Enables DNS support and DNS hostnames on the VPC |
| `EnableInternetGateway` | `'true'` | `'true'` or `'false'` | Creates and attaches an Internet Gateway |

**Conditions:**

- `EnableDns`: `EnableDnsHostnames` is `'true'`
- `CreateInternetGateway`: `EnableInternetGateway` is `'true'`
- `HasCiSuffix`: `CiSuffix` is not empty

**Resources:**

| Logical ID | Type | Created when | Name tag |
| --- | --- | --- | --- |
| `VPC` | `AWS::EC2::VPC` | Always | `{VpcNameTag}-vpc` (or `{VpcNameTag}-vpc-{CiSuffix}`) |
| `InternetGateway` | `AWS::EC2::InternetGateway` | `CreateInternetGateway` | `{VpcNameTag}-vpc-igw` (or `{VpcNameTag}-vpc-igw-{CiSuffix}`) |
| `AttachGateway` | `AWS::EC2::VPCGatewayAttachment` | `CreateInternetGateway` | n/a |

**Outputs** (no `Export` names; parents read them with `!GetAtt`):

- `VPCId`: VPC ID
- `VPCCidr`: VPC CIDR block (`!GetAtt VPC.CidrBlock`)
- `InternetGatewayId`: Internet Gateway ID, only when `CreateInternetGateway` is true

**Usage pattern in a parent stack:**

```yaml
VpcNestedStack:
  Type: AWS::CloudFormation::Stack
  Properties:
    TemplateURL: https://s3.amazonaws.com/<bucket>/cloudformation/template.yaml
    Parameters:
      Environment: !Ref Environment
      VpcNameTag: myproject
      VPCCidrBlock: 10.0.0.0/16
```

Retrieve values with `!GetAtt VpcNestedStack.Outputs.VPCId`.

## Nested Stack Pattern

- The template is self-contained and takes no inputs from other stacks.
- Parent stacks reference the uploaded file via `TemplateURL`, so the copy in S3 must match the copy in `main`.
- Outputs are plain outputs without `Export`. Add an `Export` only if a stack outside the parent needs to import the value, and say so in the PR.

## Development Commands

### Validate the template

```bash
aws cloudformation validate-template --template-body file://cloudformation/template.yaml
```

### Deploy for manual testing

`aws cloudformation deploy --parameter-overrides` takes `KEY=VALUE` pairs, not a JSON file, so pass them explicitly:

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-nested-vpc-stack \
  --parameter-overrides \
    Environment=devl \
    VpcNameTag=cfn-nested \
    CiSuffix= \
    VPCCidrBlock=10.0.0.0/16 \
    EnableDnsHostnames=true \
    EnableInternetGateway=true \
  --region us-east-1
```

For an isolated VPC, set `EnableInternetGateway=false` and use a different `VpcNameTag` and CIDR, as shown in `README.md`.

Delete the test stack when done:

```bash
aws cloudformation delete-stack --stack-name cfn-nested-vpc-stack --region us-east-1
```

## CI Workflow

### `.github/workflows/ci.yaml`

**Triggers:** `workflow_dispatch` only. The `push` and `pull_request` triggers are commented out in the current working tree, so CI does not run automatically on PRs. Re-enable them only when the user asks.

**Jobs:**

1. **load-config:** Reads `cloudformation/stack-config.json` and exposes `stack-name`, `template-file`, and `parameter-file` as outputs. Writes them to the step summary.
2. **ci-build:** Calls the reusable workflow `subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf` with `environment: ci`. The reusable workflow owns validation and deployment.
3. **generate-changelog** (main only): Runs `orhun/git-cliff-action@v4` with `cliff.toml`, then commits `CHANGELOG.md` as `github-actions[bot]` with `[skip ci]`.
4. **create-release** (main only): Runs `subhamay-bhattacharyya-gha/create-release-action@main`.

**Known gap:** `ci.yaml` references `cliff.toml`, which is not in the repository. Changelog generation fails until that file is added.

**Permissions:** `actions: write`, `contents: write`, `id-token: write`. OIDC is used for AWS access, with no long-lived keys.

### Other workflows

- `create-branch.yaml`: On issue assignment, creates a branch with prefix `CFN` and a 25-character title slug.
- `notify.yaml`: Sends a Slack notification when a PR or issue is opened.
- `setup-environments.yaml`: Manual setup of the AWS environments. Uses `.env/environments.yaml`.
- `claude.yaml`: Responds to `@claude` in issues, PR comments, and reviews.
- `claude-code-review.yaml`: Runs an automated Claude Code review on PR open, sync, and ready-for-review.

## Configuration

**`cloudformation/stack-config.json`** (read by CI):

```json
{
  "stackName": "cfn-nested-vpc-stack",
  "templateFile": "cloudformation/template.yaml",
  "parameterFile": "cloudformation/parameters.json"
}
```

**`cloudformation/parameters.json`** sets `Environment`, `VpcNameTag`, and `CiSuffix`. Other parameters use template defaults. Add a parameter here only when CI must override its default.

**`.env/environments.yaml`** maps `ci` and `devl` to the `AWS-CFN-TEMPLATES` environment and lists `us-east-1` as the region.

**GitHub `ci` environment:** The reusable CI workflow needs an AWS role that trusts the GitHub OIDC provider. Its configuration is set outside this repository.

## Commits and Releases

- Write commit messages in conventional format (`feat:`, `fix:`, `docs:`, `chore:`, and so on). The changelog is generated from them.
- Changelog and release creation run only on `main`, through the `ci.yaml` jobs above.
- `BREAKING CHANGE:` in a commit body marks a breaking change.
- `npx cz commit` and `npm run release` no longer exist. Write commit messages by hand.

## When Modifying the Template

1. Edit `cloudformation/template.yaml`.
2. If a new parameter needs a non-default value in CI, add it to `cloudformation/parameters.json`.
3. Update `README.md`: the parameters table, outputs, and usage examples.
4. Run `aws cloudformation validate-template` on the template.
5. Deploy to a test stack if the change affects resources, then delete the stack.
6. Open a PR with a conventional commit title.

## Naming and Tagging

- VPC: `{VpcNameTag}-vpc`, with `-{CiSuffix}` appended when set
- Internet Gateway: `{VpcNameTag}-vpc-igw`, with `-{CiSuffix}` appended when set
- All resources: `Environment` tag from the `Environment` parameter

## Dev Container

`.devcontainer/devcontainer.json` provides Node.js 20 and the GitHub Copilot extension. The repository no longer uses npm, so the Node feature is not required for template work.

## Branch Naming

Feature branches follow `{type}/CFN-{issue-number}-{slug}`, for example `feature/CFN-42-add-encryption`. `create-branch.yaml` generates branches from assigned issues with the `CFN` prefix. Main is the release branch. Feature work merges back through a PR.
