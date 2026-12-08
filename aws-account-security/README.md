# AWS Account Security and Identity Management

## Overview
Configured a secure AWS account environment using identity management, multi-factor authentication, group-based access control and billing monitoring.

## AWS Services Used
- AWS Identity and Access Management (IAM)
- AWS IAM Identity Center
- AWS Budgets
- AWS Billing and Cost Management

## Implementation

### Root Account Security
- Enabled multi-factor authentication (MFA) on the AWS root account.
- Established a separate administrative identity for routine AWS operations.

### Identity and Access Management
- Enabled IAM Identity Center in the London region (eu-west-2).
- Created a Cloud-Administrators group.
- Created and activated an Identity Center user.
- Configured the AdministratorAccess permission set.
- Assigned administrative permissions through group membership.
- Removed the redundant direct user assignment.
- Enabled MFA for the administrative user.

### Billing and Cost Management
- Configured an AWS billing budget.
- Configured email notifications for spending alerts.
- Enabled IAM access to billing information.
- Verified billing access using the federated administrator account.

## Verification
- Successfully authenticated through the AWS access portal.
- Verified administrator permissions through group membership.
- Confirmed MFA configuration.
- Verified access to AWS billing information.

## Security Best Practices
- Avoid using the root account for routine operations.
- Enforce multi-factor authentication.
- Manage permissions through groups.
- Use temporary credentials where possible.
- Monitor AWS expenditure.
- Apply least-privilege permissions to workload-specific roles.
- Never publish credentials or authentication secrets.

## Outcome
Established a secure AWS foundation for future cloud infrastructure deployment, automation and monitoring projects.

## Next Steps
- Document and verify AWS CLI authentication using Single Sign-On (SSO).
- Deploy secure AWS cloud infrastructure.
- Implement infrastructure automation using Terraform.
- Configure cloud monitoring and incident response.


## Practical Evidence

The following screenshots demonstrate the implementation
and verification of AWS account security controls.

| Evidence | Screenshot |
| --- | --- |
| Root account MFA | [View screenshot](screenshots/01-root-mfa.png) |
| IAM Identity Center | [View screenshot](screenshots/02-iam-identity-center.png) |
| Cloud-Administrators group | [View screenshot](screenshots/03-cloud-administrators-group.png) |
| AdministratorAccess permission set | [View screenshot](screenshots/04-administrator-access-permission-set.png) |
| Identity Center user MFA | [View screenshot](screenshots/05-identity-center-user-mfa.png) |
| AWS access portal | [View screenshot](screenshots/06-aws-access-portal.png) |
| AWS billing budget | [View screenshot](screenshots/07-aws-billing-budget.png) |

Account identifiers and sensitive information have been
redacted from the screenshots where appropriate.
