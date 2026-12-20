# terraformautomation

A small Terraform example that launches one EC2 instance with secure defaults.

- The AMI is looked up from the Amazon Linux 2023 SSM parameter, so it never goes stale.
- IMDSv2 is required for instance metadata.
- The root volume is encrypted.
- No SSH key or open inbound ports are configured. Use AWS Systems Manager Session Manager to connect.

```bash
terraform init
terraform plan
terraform apply
terraform destroy   # when finished
```
