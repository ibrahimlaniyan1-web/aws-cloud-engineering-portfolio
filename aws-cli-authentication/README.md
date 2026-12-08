# AWS CLI Authentication Using IAM Identity Center

## Overview
Configured secure command-line access to AWS using AWS CLI v2 and IAM Identity Center (Single Sign-On), enabling authentication through temporary security credentials instead of long-term access keys.

## AWS Services and Tools Used
- AWS CLI v2
- AWS IAM Identity Center
- AWS Identity and Access Management (IAM)
- AWS Security Token Service (STS)
- macOS Terminal

## Implementation

### AWS CLI Configuration
- Verified AWS CLI v2 installation.
- Configured AWS CLI authentication using IAM Identity Center.
- Established a named SSO session and AWS CLI profile.
- Configured the IAM Identity Center region.
- Selected the authorised AWS account and AdministratorAccess permission set.
- Configured JSON as the default output format.

### Secure Authentication
- Authenticated through the AWS access portal.
- Established a federated administrative session.
- Used temporary security credentials instead of permanent access keys.
- Verified successful command-line authentication using AWS STS.

## Verification

The following commands were used to configure and verify AWS CLI authentication:

```bash
aws --version
aws configure sso
aws sso login --profile "cloud admin"
aws sts get-caller-identity --profile "cloud admin"
```

The AWS STS response confirmed successful authentication through an assumed administrative role.

## Security Best Practices
- Avoid using root credentials for routine operations.
- Use temporary security credentials instead of long-term access keys.
- Enforce multi-factor authentication.
- Manage access through IAM Identity Center.
- Apply least-privilege permissions to workload-specific roles.
- Never publish authentication tokens or credentials.

## Outcome
Established secure command-line access to AWS, providing a foundation for infrastructure deployment, automation and cloud resource management.

## Next Steps
- Deploy and manage AWS infrastructure using the CLI.
- Implement secure cloud networking.
- Develop infrastructure automation using Terraform.
- Configure cloud monitoring and logging.



## Practical Evidence

The following screenshots demonstrate the configuration,
authentication and verification of secure AWS CLI access
using IAM Identity Center.

| Evidence | Screenshot |
| --- | --- |
| AWS CLI version | [View screenshot](screenshots/01-aws-cli-version.png) |
| AWS CLI profile configuration | [View screenshot](screenshots/02-aws-cli-profile.png) |
| SSO authentication | [View screenshot](screenshots/03-sso-login.png) |
| AWS STS identity verification | [View screenshot](screenshots/04-aws-sts-identity.png) |

Account identifiers, credential values and authentication URLs
have been redacted from the screenshots where appropriate.

