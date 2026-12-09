## [unreleased]

### 🚀 Features

- Implement nested CloudFormation template for VPC creation with optional Internet Gateway
- Add optional CI suffix parameter for resource naming in CloudFormation templates
- Add VpcNameTag parameter to parameters.json for resource tagging

### 🐛 Bug Fixes

- Restore push and pull_request triggers in CI workflow for CloudFormation
- Update CI build workflow to use the latest version of reusable workflow
- Rename Environment parameter to EnvironmentName in parameters.json
- Rename EnvironmentName parameter to Environment in CloudFormation templates
- Update CI workflow description and README title for clarity
- Remove period from README title for consistency
- Update VpcNameTag in parameters.json and comment out unused CI workflow triggers

### ⚙️ Miscellaneous Tasks

- Update repository references and add CloudFormation templates for S3 bucket setup
- Remove semantic release configuration and related scripts
