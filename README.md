# AWS IAM User Management with Terraform

## Description
Automate AWS IAM user provisioning with Terraform using YAML configuration. Create users, generate secure passwords, and attach IAM policies dynamically. Supports multiple policy attachments per user with a declarative approach for efficient access management at scale.

## Overview
This project provides an Infrastructure as Code (IaC) solution for managing AWS IAM users and their permissions using Terraform. It reads user configurations from a YAML file and automatically creates IAM users, generates login profiles with secure passwords, and attaches the specified AWS managed policies.

## Features
- 🚀 **Automated User Creation**: Create multiple IAM users from a single YAML configuration
- 🔐 **Secure Password Generation**: Automatically generates 12-character passwords for each user
- 📋 **Dynamic Policy Attachment**: Attach multiple AWS managed policies per user
- 📝 **YAML-Based Configuration**: Easy-to-maintain user definitions in YAML format
- 🔄 **Lifecycle Management**: Prevents accidental password changes after initial creation
- 🎯 **Scalable Design**: Efficiently handles multiple users and policies using Terraform loops

## Prerequisites
- [Terraform](https://www.terraform.io/downloads.html) >= 1.0
- AWS Account with appropriate IAM permissions
- AWS CLI configured with credentials
- Basic understanding of Terraform and AWS IAM

## Project Structure
```
aws-IAM-Management/
├── main.tf       # Terraform configuration for IAM resources
├── users.yaml    # User definitions and policy assignments
└── README.md     # This file
```

## Usage

### 1. Configure Users
Edit the `users.yaml` file to define your users and their roles:

```yaml
users:
  - username: raju
    roles: [AmazonEC2FullAccess]
  - username: sham
    roles: [AmazonS3ReadOnlyAccess]
  - username: baburao
    roles: [AmazonS3ReadOnlyAccess, AmazonEC2FullAccess]
```

### 2. Initialize Terraform
```bash
terraform init
```

### 3. Review the Plan
```bash
terraform plan
```

### 4. Apply the Configuration
```bash
terraform apply
```

### 5. Retrieve User Passwords
After applying, retrieve the generated passwords:
```bash
terraform output
```

Or for specific users:
```bash
terraform state show aws_iam_user_login_profile.profile[\"username\"]
```

## Configuration Details

### Users YAML Format
```yaml
users:
  - username: <string>      # IAM username
    roles:                  # List of AWS managed policy names
      - <PolicyName1>
      - <PolicyName2>
```

### Supported AWS Managed Policies
You can use any AWS managed policy name, such as:
- `AmazonEC2FullAccess`
- `AmazonS3ReadOnlyAccess`
- `AmazonS3FullAccess`
- `PowerUserAccess`
- `ReadOnlyAccess`
- `IAMReadOnlyAccess`

[View all AWS managed policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html)

## Resources Created
- **IAM Users**: One per username in `users.yaml`
- **IAM Login Profiles**: Password credentials for console access
- **IAM Policy Attachments**: Links users to specified AWS managed policies

## Security Considerations
- ⚠️ **Password Storage**: Generated passwords are stored in Terraform state. Use remote state with encryption.
- 🔒 **Least Privilege**: Only attach policies that users actually need
- 🔐 **State File Security**: Protect your `terraform.tfstate` file as it contains sensitive data
- 🔄 **Password Rotation**: Consider implementing password rotation policies
- 📊 **Audit**: Enable CloudTrail for IAM activity monitoring

## Cleanup
To remove all created resources:
```bash
terraform destroy
```

## Customization

### Change Password Length
Modify the `password_length` parameter in the `aws_iam_user_login_profile` resource:
```hcl
password_length = 16  # Change to desired length
```

### Add Custom Policies
To attach custom or inline policies, extend the configuration with additional resources.

## Troubleshooting

### Issue: Duplicate User Error
**Solution**: Ensure all usernames in `users.yaml` are unique.

### Issue: Policy Not Found
**Solution**: Verify the policy name matches exactly with AWS managed policy names.

### Issue: Permission Denied
**Solution**: Ensure your AWS credentials have IAM administrative permissions.

## Contributing
Feel free to submit issues or pull requests for improvements.

## License
This project is open source and available under the MIT License.

## Author
Created by Ayush Gupta with ❤️ using Terraform and AWS

## References
- [Terraform AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [AWS IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Terraform for_each Documentation](https://www.terraform.io/language/meta-arguments/for_each)
