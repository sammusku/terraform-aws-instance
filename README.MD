# 🚀 Terraform AWS EC2 Instance Module

This Terraform module creates an **Amazon EC2 instance** in AWS with configurable inputs such as project name, environment, AMI ID, instance type, security groups, and tags.

It is designed to be reusable across different projects and environments.

---

## 📌 Module Overview

This module allows you to:

- ✅ Create an EC2 instance
- ✅ Specify custom AMI
- ✅ Override instance type (default: `t3.micro`)
- ✅ Attach multiple security groups
- ✅ Apply custom tags
- ✅ Retrieve instance ID and IP addresses as outputs

---

# 📥 Inputs

Below are the input variables required for this module:

| Variable Name | Type | Required | Default | Description |
|---------------|------|----------|----------|-------------|
| **project** | string | ✅ Yes | - | Project name (e.g., `roboshop`, `expense`) |
| **environment** | string | ✅ Yes | - | Environment name (e.g., `dev`, `uat`, `prod`) |
| **ami_id** | string | ✅ Yes | - | AMI ID for the EC2 instance |
| **instance_type** | string | ❌ No | `t3.micro` | EC2 instance type (can be overridden) |
| **sg_ids** | list(string) | ✅ Yes | - | List of Security Group IDs to attach |
| **tags** | map(string) | ❌ No | `{}` | Additional tags to apply |

---

# 📤 Outputs

This module exports the following outputs:

| Output Name | Description |
|-------------|-------------|
| **instance_id** | ID of the created EC2 instance |
| **public_ip** | Public IP address of the instance |
| **private_ip** | Private IP address of the instance |

---
