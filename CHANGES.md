# Changes in this revision

- Moved the Terraform out of README.md into `main.tf`.
- Fixed a syntax error: a curly quote (”) ended the `instance_type` string.
- Replaced the hardcoded 2017 AMI ID with a lookup of the current Amazon Linux 2023 image.
- Required IMDSv2, encrypted the root volume, and added a `.gitignore` for state files.
