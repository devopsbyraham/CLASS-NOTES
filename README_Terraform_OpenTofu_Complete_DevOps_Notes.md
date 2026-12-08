# 🏗️ Terraform & OpenTofu — Complete DevOps Notes

> GitHub-ready Infrastructure as Code (IaC) handbook covering Terraform fundamentals, state, backends, providers, variables, workspaces, modules, dynamic blocks, functions, secrets, Vault, provisioners, multi-cloud provisioning, Terraformer, Terrascan and OpenTofu.

![Terraform](https://img.shields.io/badge/Terraform-IaC-844FBA?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws&logoColor=white)
![Azure](https://img.shields.io/badge/Cloud-Azure-0078D4?logo=microsoftazure&logoColor=white)
![GCP](https://img.shields.io/badge/Cloud-GCP-4285F4?logo=googlecloud&logoColor=white)

---

## 📚 Table of Contents

- [1. Terraform Overview](#1-terraform-overview)
- [2. Terraform Workflow](#2-terraform-workflow)
- [3. Terraform Debugging Logs](#3-terraform-debugging-logs)
- [4. Terraform State File](#4-terraform-state-file)
- [5. State Locking](#5-state-locking)
- [6. Terraform Backends](#6-terraform-backends)
- [7. S3 Backend and State Locking](#7-s3-backend-and-state-locking)
- [8. Migrating Between Backends](#8-migrating-between-backends)
- [9. State Refresh](#9-state-refresh)
- [10. Partial Backend Configuration](#10-partial-backend-configuration)
- [11. Terraform State Commands](#11-terraform-state-commands)
- [12. Providers and Provider Versions](#12-providers-and-provider-versions)
- [13. Terraform Block](#13-terraform-block)
- [14. Local Values](#14-local-values)
- [15. Comments](#15-comments)
- [16. TLS and Local Providers](#16-tls-and-local-providers)
- [17. Input, Output and Local Variables](#17-input-output-and-local-variables)
- [18. Terraform Data Types](#18-terraform-data-types)
- [19. Variables with count and Lists](#19-variables-with-count-and-lists)
- [20. Map Variables](#20-map-variables)
- [21. tfvars Files](#21-tfvars-files)
- [22. Passing Variables through CLI and Environment](#22-passing-variables-through-cli-and-environment)
- [23. Variable Precedence](#23-variable-precedence)
- [24. Workspaces](#24-workspaces)
- [25. Dynamic Blocks](#25-dynamic-blocks)
- [26. Modules](#26-modules)
- [27. Module Inputs and Outputs](#27-module-inputs-and-outputs)
- [28. Public Modules](#28-public-modules)
- [29. Terraform Graph](#29-terraform-graph)
- [30. Terraform Cloud and Remote Backend](#30-terraform-cloud-and-remote-backend)
- [31. Terraform Functions](#31-terraform-functions)
- [32. Managing Secrets](#32-managing-secrets)
- [33. HashiCorp Vault Integration](#33-hashicorp-vault-integration)
- [34. Provisioners](#34-provisioners)
- [35. Data Sources and Variable Validation](#35-data-sources-and-variable-validation)
- [36. Provision Azure with Terraform](#36-provision-azure-with-terraform)
- [37. Provision GCP with Terraform](#37-provision-gcp-with-terraform)
- [38. OpenTofu](#38-opentofu)
- [39. Terraformer — Import Existing Infrastructure](#39-terraformer--import-existing-infrastructure)
- [40. Terrascan — IaC Security Scanning](#40-terrascan--iac-security-scanning)
- [41. Production Best Practices and Corrections](#41-production-best-practices-and-corrections)

---

## 1. Terraform Overview

**Terraform** is an Infrastructure as Code (IaC) tool used to define, provision and manage infrastructure through declarative configuration files.

### Why Terraform?

- Provision infrastructure using code.
- Reuse configurations across development, testing and production.
- Support multiple cloud providers and platforms.
- Track infrastructure changes through version control.
- Review proposed changes before applying them.
- Build reusable modules for teams.

### Important terminology

| Term | Simple meaning |
|---|---|
| Provider | Plugin that interacts with a platform/API |
| Resource | Infrastructure object Terraform manages |
| Data source | Reads information about existing infrastructure |
| Variable | Input value supplied to configuration |
| Local | Reusable expression/value inside a module |
| Output | Value exposed after Terraform operations |
| State | Mapping between Terraform configuration and real objects |
| Backend | Defines where and how state is stored |
| Module | Reusable collection of Terraform configuration |
| Plan | Preview of proposed changes |
| Apply | Execute proposed infrastructure changes |

---

## 2. Terraform Workflow

```text
Write Terraform Configuration (.tf)
              |
              v
        terraform init
              |
              v
        terraform validate
              |
              v
         terraform plan
              |
              v
         terraform apply
              |
              v
      Infrastructure Created
              |
              v
        terraform destroy
```

### Essential commands

```bash
terraform version
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
terraform destroy
```

| Command | Purpose |
|---|---|
| `terraform init` | Initializes working directory, downloads providers/modules and configures backend |
| `terraform fmt` | Formats Terraform files |
| `terraform validate` | Checks configuration syntax and internal consistency |
| `terraform plan` | Shows proposed changes |
| `terraform apply` | Applies changes |
| `terraform destroy` | Destroys resources managed by the configuration |
| `terraform output` | Displays outputs |
| `terraform providers` | Shows provider requirements |

---

## 3. Terraform Debugging Logs

Terraform supports log levels such as `TRACE`, `DEBUG`, `INFO`, `WARN` and `ERROR`. `TRACE` is the most verbose.

```bash
export TF_LOG=TRACE
export TF_LOG_PATH="terraform-debug.log"

terraform init
terraform plan
```

Disable logging after troubleshooting:

```bash
unset TF_LOG
unset TF_LOG_PATH
```

**Security note:** Debug logs can contain sensitive information. Store them securely and inspect/redact them before sharing.

---

## 4. Terraform State File

**Definition:** Terraform state stores the mapping and metadata Terraform needs to manage real infrastructure objects.

By default, the local backend stores state in:

```text
terraform.tfstate
```

A previous state snapshot may be saved as:

```text
terraform.tfstate.backup
```

### Why does Terraform need state?

- Maps Terraform resource addresses to real resource IDs.
- Stores resource attributes and metadata.
- Helps Terraform determine what needs to change.
- Supports dependency and operation planning.

### When is state refreshed?

Terraform normally refreshes remote objects during planning and applying so it can compare real infrastructure with the configuration and stored state.

**Important:** State is not simply a full, always-perfect copy of every cloud resource. It is Terraform's record used to manage resources.

### Protect the state file

State may contain passwords, private keys, connection strings and other sensitive values. Treat it as sensitive data.

- Restrict read/write access.
- Encrypt state at rest and in transit.
- Enable versioning/backups.
- Use remote state for team collaboration.
- Never commit state files to a public repository.

Add to `.gitignore`:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
crash.log
*.tfvars
*.tfvars.json
override.tf
override.tf.json
.terraformrc
terraform.rc
```

Only ignore variable files if they contain environment-specific or sensitive values; commit safe example files such as `terraform.tfvars.example`.

---

## 5. State Locking

**Definition:** State locking prevents multiple Terraform operations from modifying the same state at the same time.

### Why is locking required?

Imagine two developers using the same state:

```text
Developer 1                  Developer 2
     |                            |
terraform apply              terraform destroy
     |                            |
     +---------- State -----------+
                  |
             LOCK ACQUIRED
                  |
       Only one operation proceeds
                  |
             LOCK RELEASED
                  |
        Next operation can proceed
```

Without locking, concurrent operations can result in state conflicts or unexpected infrastructure changes.

### Important points

1. Terraform locks state when the selected backend supports locking and an operation requires it.
2. Other operations that need the lock wait or fail, depending on command and lock timeout.
3. Not every backend supports locking.
4. Do not manually edit a state file while Terraform is operating.
5. Force-unlock only when you are certain the lock is stale and no operation is running.

Command:

```bash
terraform force-unlock LOCK_ID
```

Use this as a recovery operation, not a routine command. A wrong force-unlock can permit concurrent state operations.

---

## 6. Terraform Backends

**Definition:** A backend determines where Terraform stores state and how operations such as state locking are handled.

### Default backend: local

By default, Terraform uses the local backend and stores state in the working directory.

```text
Project/
├── main.tf
├── provider.tf
└── terraform.tfstate
```

### Why use a remote backend?

- Centralized state management.
- Team collaboration.
- Controlled access.
- State versioning and recovery, when configured.
- Remote locking, when supported.
- Better operational separation from developer workstations.

Common backend choices include local, S3, AzureRM, GCS, Terraform Cloud and other supported remote backends.

---

## 7. S3 Backend and State Locking

Amazon S3 is commonly used to store Terraform state centrally.

### Advantages

- Centralized state storage.
- Team access through IAM.
- Encryption at rest.
- Versioning and recovery.
- Scalable object storage.
- Supports collaboration when combined with appropriate locking.

### Example S3 backend configuration

```hcl
provider "aws" {
  region = "us-east-1"
}

terraform {
  backend "s3" {
    bucket       = "YOUR_UNIQUE_STATE_BUCKET"
    key          = "dev/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}

resource "aws_instance" "one" {
  ami           = "REPLACE_WITH_VALID_AMI_ID"
  instance_type = "t3.micro"

  tags = {
    Name = "dev-server"
  }
}
```

**Version note:** Native S3 lock files (`use_lockfile = true`) are supported by current Terraform versions beginning with Terraform 1.10. Verify your Terraform version and backend documentation.

Older training material often uses DynamoDB tables for S3 backend locking. DynamoDB-based locking is deprecated in newer Terraform releases; prefer native S3 lock files for new configurations when supported. Follow the exact version-specific migration guidance if maintaining an older setup.

### S3 setup checklist

1. Create an S3 bucket with a globally unique name.
2. Enable bucket versioning.
3. Enable server-side encryption.
4. Block public access.
5. Configure least-privilege IAM access.
6. Configure the S3 backend in Terraform.
7. Run `terraform init`.
8. Verify state is stored in the expected bucket/key.

### Initialize backend

```bash
terraform init
```

If the backend configuration changes:

```bash
terraform init -reconfigure
```

If migrating an existing local state into the new backend:

```bash
terraform init -migrate-state
```

### Locking lab

When two developers use the same remote state:

- Developer 1 starts an apply/destroy operation and acquires the lock.
- Developer 2 starts another operation against the same state.
- The second operation cannot proceed until the lock is released or times out.
- Once the first operation finishes, Terraform releases the lock.

The state lock is not a lock on the cloud resources themselves; it protects Terraform state operations.

---

## 8. Migrating Between Backends

### S3 to local backend

1. Remove the S3 backend configuration from the `terraform` block.
2. Keep the provider and resource configuration.
3. Run the migration command.
4. Verify the local state and compare the plan.

Example:

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "one" {
  ami           = "REPLACE_WITH_VALID_AMI_ID"
  instance_type = "t3.micro"

  tags = {
    Name = "dev-server"
  }
}
```

Migrate:

```bash
terraform init -migrate-state
terraform state list
terraform plan
```

**Caution:** Back up the current remote state before migration. Do not delete the S3 object until the migration is verified and your recovery plan is clear.

---

## 9. State Refresh

Refresh means reconciling information in Terraform state with the real infrastructure.

### Refresh-only plan

```bash
terraform plan -refresh-only
```

Apply the refresh-only changes to state:

```bash
terraform apply -refresh-only
```

This updates state to reflect observed remote changes without changing the remote infrastructure to match the configuration.

### Disable refresh

```bash
terraform plan -refresh=false
terraform apply -refresh=false
```

Use `-refresh=false` only for specific troubleshooting/advanced workflows. It can cause Terraform to plan using stale state information.

**Correction:** The legacy `terraform refresh` command is deprecated. Prefer `plan -refresh-only` and `apply -refresh-only`.

---

## 10. Partial Backend Configuration

A backend can be configured using a partial backend block and values supplied during `terraform init`.

Example local backend:

```hcl
terraform {
  backend "local" {}
}
```

Initialize with a backend configuration value:

```bash
terraform init \
  -backend-config="path=state_data/terraform.dev.tfstate"
```

A local backend can also be configured directly:

```hcl
terraform {
  backend "local" {
    path = "/tmp/abc.tfstate"
  }
}
```

Backend configuration is initialized separately from normal input variables. Terraform does not allow arbitrary `var.*` references in backend configuration.

---

## 11. Terraform State Commands

The `terraform state` command family is used for advanced state inspection and management.

```bash
# List resources tracked in state
terraform state list

# Show one resource
terraform state show aws_subnet.two

# Move/rename a resource address in state
terraform state mv aws_subnet.two aws_subnet.three

# Remove a resource from state tracking (does not destroy real resource)
terraform state rm aws_subnet.three

# Pull current state from backend to stdout
terraform state pull
```

### Important distinction

`terraform state rm` removes the resource from Terraform state; it does not delete the real cloud resource.

`terraform state mv` changes the address Terraform uses to track a resource; it does not rename the cloud resource itself.

Always back up state before advanced state operations.

---

## 12. Providers and Provider Versions

**Definition:** A provider is a plugin that allows Terraform to interact with an API or platform, such as AWS, Azure, GCP, Kubernetes or GitHub.

### Provider categories

The Registry historically groups providers as:

1. Official
2. Partner
3. Community

Provider ownership and publishing status can change; check the Terraform Registry for the current publisher and support status.

### AWS provider example

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.70"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}
```

### Useful commands

```bash
terraform init
terraform providers
terraform version
```

When a new provider is added or provider constraints change, run:

```bash
terraform init
```

To update providers within the configured version constraints:

```bash
terraform init -upgrade
```

**Best practice:** Pin compatible provider versions and commit `.terraform.lock.hcl` so team members use consistent provider selections.

---

## 13. Terraform Block

The `terraform` block contains Terraform-level configuration, such as required Terraform version, required providers and backend configuration.

```hcl
terraform {
  required_version = ">= 1.9.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.70"
    }
  }
}
```

Check installed version:

```bash
terraform version
```

---

## 14. Local Values

A `locals` block defines named expressions that can be reused inside a module.

### Example

```hcl
provider "aws" {
  region = "us-east-1"
}

locals {
  env = "test"
}

resource "aws_vpc" "one" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "${local.env}-vpc"
  }
}

resource "aws_subnet" "two" {
  vpc_id     = aws_vpc.one.id
  cidr_block = "10.0.1.0/24"

  tags = {
    Name = "${local.env}-subnet"
  }
}

resource "aws_instance" "three" {
  subnet_id     = aws_subnet.two.id
  ami           = "REPLACE_WITH_VALID_AMI_ID"
  instance_type = "t3.micro"

  tags = {
    Name = "${local.env}-server"
  }
}
```

**Remember:** Reference a local value with `local.<name>`.

---

## 15. Comments

Terraform supports three comment styles:

```hcl
# Single-line comment

// Single-line comment

/*
Multi-line
comment
*/
```

Commenting out a resource block removes it from the active configuration. If Terraform previously managed that resource, a subsequent plan may propose destroying it unless the resource is retained elsewhere or removed from state intentionally.

---

## 16. TLS and Local Providers

The TLS provider supplies resources for working with TLS keys, certificates and certificate signing requests. The Local provider can write local files.

### Example: Generate an RSA private key and write it locally

```hcl
terraform {
  required_providers {
    tls = {
      source  = "hashicorp/tls"
      version = "~> 4.0"
    }

    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

resource "tls_private_key" "rsa_example" {
  algorithm = "RSA"
  rsa_bits  = 4096
}

resource "local_sensitive_file" "private_key_pem" {
  content         = tls_private_key.rsa_example.private_key_pem
  filename        = "${path.module}/devops.pem"
  file_permission = "0600"
}
```

**Security warning:** The private key is sensitive and may also be present in Terraform state. Protect the state and local file. Do not upload private keys to public repositories or unprotected S3 buckets.

---

## 17. Input, Output and Local Variables

Terraform variables help reuse the same code with different values and environments.

| Variable type | Purpose |
|---|---|
| Input variable | Value supplied to a module |
| Output value | Value exposed from a module |
| Local value | Named expression used inside a module |

### Input variable example

```hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}
```

Reference:

```hcl
instance_type = var.instance_type
```

### Output value example

```hcl
output "instance_public_ip" {
  description = "Public IP of the EC2 instance"
  value       = aws_instance.example.public_ip
}
```

Display outputs:

```bash
terraform output
terraform output instance_public_ip
```

---

## 18. Terraform Data Types

| Type | Description | Example |
|---|---|---|
| `string` | Text | `"dev"` |
| `number` | Numeric value | `2`, `300` |
| `bool` | Boolean | `true`, `false` |
| `list(string)` | Ordered list of strings | `["t3.micro", "t3.small"]` |
| `map(string)` | Key/value string map | `{ env = "dev" }` |
| `object({...})` | Named attributes with defined types | `{ name = "app", size = 2 }` |
| `tuple([...])` | Ordered values with possibly different types | `["app", 2, true]` |
| `set(string)` | Unique unordered strings | `toset(["dev", "test"])` |

---

## 19. Variables with count and Lists

### String and number variables

`main.tf`:

```hcl
provider "aws" {
  region = var.region
}

resource "aws_instance" "raham" {
  count         = var.instance_count
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name = "Raham-${count.index + 1}"
  }
}
```

`variables.tf`:

```hcl
variable "region" {
  type    = string
  default = "us-east-1"
}

variable "ami_id" {
  type        = string
  description = "Valid AMI ID for the selected region"
}

variable "instance_count" {
  type    = number
  default = 3
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}
```

### List variable example

`main.tf`:

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "one" {
  count         = length(var.instance_types)
  ami           = var.ami_id
  instance_type = var.instance_types[count.index]

  tags = {
    Name = var.instance_names[count.index]
  }
}
```

`variables.tf`:

```hcl
variable "ami_id" {
  type        = string
  description = "Valid AMI ID for this region"
}

variable "instance_types" {
  type    = list(string)
  default = ["t3.micro", "t3.small", "t3.medium", "t3.large"]
}

variable "instance_names" {
  type    = list(string)
  default = ["dev-server", "test-server", "uat-server", "prod-server"]
}
```

The two lists must have matching lengths. For larger configurations, consider using `for_each` with a map to keep each instance's name and type together.

---

## 20. Map Variables

`main.tf`:

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "one" {
  ami           = var.ami_id
  instance_type = var.instance_type
  tags          = var.tags
}
```

`variables.tf`:

```hcl
variable "ami_id" {
  type = string
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}

variable "tags" {
  type = map(string)

  default = {
    Name        = "MyInstance"
    Environment = "Development"
    Client      = "TCS"
  }
}
```

---

## 21. tfvars Files

A `.tfvars` file stores variable values separately from the Terraform configuration.

Terraform automatically loads these conventional files:

```text
terraform.tfvars
terraform.tfvars.json
*.auto.tfvars
*.auto.tfvars.json
```

Other filenames, such as `dev.tfvars` or `prod.tfvars`, must be supplied explicitly using `-var-file`.

### Configuration

`main.tf`:

```hcl
provider "aws" {
  region = var.region
}

resource "aws_instance" "one" {
  count         = var.instance_count
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name = var.instance_name
  }
}
```

`variables.tf`:

```hcl
variable "region" {
  type    = string
  default = "us-east-1"
}

variable "ami_id" {
  type = string
}

variable "instance_count" {
  type = number
}

variable "instance_type" {
  type = string
}

variable "instance_name" {
  type = string
}
```

`dev.tfvars`:

```hcl
ami_id         = "REPLACE_WITH_VALID_AMI_ID"
instance_count = 1
instance_type  = "t3.micro"
instance_name  = "dev-server"
```

`test.tfvars`:

```hcl
ami_id         = "REPLACE_WITH_VALID_AMI_ID"
instance_count = 2
instance_type  = "t3.medium"
instance_name  = "test-server"
```

Run:

```bash
terraform plan -var-file="dev.tfvars"
terraform apply -var-file="dev.tfvars"

terraform plan -var-file="test.tfvars"
terraform apply -var-file="test.tfvars"
```

Use separate state/workspaces or separate root configurations when managing independent environments. Merely changing a tfvars file does not create an isolated state.

---

## 22. Passing Variables through CLI and Environment

### Method 1 — Standard commands

```bash
terraform apply
terraform destroy
```

### Method 2 — Pass a variable through CLI

```bash
terraform apply -var="instance_type=t3.micro"
```

Multiple variables can be passed using multiple `-var` arguments:

```bash
terraform apply \
  -var="instance_type=t3.micro" \
  -var="instance_count=2"
```

Or use a file:

```bash
terraform apply -var-file="dev.tfvars"
```

### Environment variables

Terraform automatically maps environment variables beginning with `TF_VAR_` to input variables.

Linux/macOS:

```bash
export TF_VAR_region="us-east-1"
export TF_VAR_instance_type="t3.micro"
export TF_VAR_instance_count=2
```

For complex values, use valid HCL/JSON syntax:

```bash
export TF_VAR_instance_types='["t3.micro","t3.medium"]'
export TF_VAR_tagmap='{"Environment":"dev","Project":"demo"}'
```

PowerShell:

```powershell
$env:TF_VAR_instance_type = "t3.micro"
$env:TF_VAR_instance_count = "1"
$env:TF_VAR_instance_name = "abcd"
```

Do not use environment variables as a reason to expose secrets in shell history or CI logs.

---

## 23. Variable Precedence

Terraform variable precedence, from lower to higher priority, is broadly:

1. Variable defaults in configuration.
2. Environment variables (`TF_VAR_name`).
3. `terraform.tfvars` and `terraform.tfvars.json`.
4. `*.auto.tfvars` and `*.auto.tfvars.json` (lexical order).
5. `-var` and `-var-file` CLI options (later command-line assignments can override earlier ones).

**Correction:** CLI values have higher precedence than auto-loaded tfvars files and environment variables. Variable declarations in `variables.tf` define types/defaults; they are not a separate precedence layer above environment variables.

---

## 24. Workspaces

Terraform workspaces allow one configuration and one backend to manage multiple separate state instances.

Default workspace:

```text
default
```

### Workspace commands

```bash
terraform workspace list
terraform workspace new dev
terraform workspace show
terraform workspace select dev
terraform workspace delete dev
```

Each workspace has its own state. With the local backend, non-default workspace state is stored under `terraform.tfstate.d`.

### Example environment workflow

```bash
terraform workspace new dev
terraform workspace select dev
terraform plan -var-file="dev.tfvars"
terraform apply -var-file="dev.tfvars"

terraform workspace new test
terraform workspace select test
terraform plan -var-file="test.tfvars"
terraform apply -var-file="test.tfvars"
```

### Delete a workspace safely

1. Select the workspace to be deleted.
2. Destroy its managed resources if that is the intended outcome.
3. Switch to another workspace.
4. Delete the now-empty workspace.

```bash
terraform workspace select test
terraform destroy -var-file="test.tfvars"

terraform workspace select default
terraform workspace delete test
```

You cannot delete the currently selected workspace or the `default` workspace.

**Production note:** Workspaces are not a complete environment-isolation or access-control solution. For environments requiring separate credentials, permissions, lifecycles or blast-radius boundaries, consider separate root configurations and/or separate backends.

---

## 25. Dynamic Blocks

A `dynamic` block generates repeated nested blocks from a collection. It helps avoid duplicating nested configuration such as security-group ingress rules.

### Example: Security group ingress rules

```hcl
provider "aws" {
  region = "us-east-1"
}

locals {
  ingress_rules = [
    { port = 443, cidr = "10.0.0.0/16" },
    { port = 80,  cidr = "10.0.0.0/16" }
  ]
}

resource "aws_security_group" "allow_web" {
  name        = "terraform-web-sg"
  description = "Allow web traffic from the approved network"

  dynamic "ingress" {
    for_each = local.ingress_rules

    content {
      description = "Application port ${ingress.value.port}"
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = [ingress.value.cidr]
    }
  }

  tags = {
    Name = "terraform-web-sg"
  }
}
```

**Security note:** The original notes used `0.0.0.0/0` for SSH/HTTP/HTTPS. Avoid opening SSH (`22`) to the entire internet. Restrict ingress to trusted CIDR ranges or use managed access mechanisms such as SSM Session Manager.

---

## 26. Modules

**Definition:** A Terraform module is a collection of Terraform configuration files managed together as a reusable unit.

### Why modules?

- Reuse infrastructure code.
- Improve organization.
- Standardize deployments.
- Simplify maintenance.
- Share approved infrastructure patterns.

### Module types

- **Root module:** The working directory where Terraform commands are run.
- **Child module:** A module called by another module.

### Example directory structure

```text
project/
├── main.tf
├── variables.tf
├── outputs.tf
└── modules/
    ├── my_instance/
    │   └── main.tf
    ├── s3_module/
    │   └── main.tf
    └── vpc_module/
        └── main.tf
```

### Root module

`main.tf`:

```hcl
provider "aws" {
  region = "us-east-1"
}

module "vpc" {
  source = "./modules/vpc_module"
}

module "ec2" {
  source = "./modules/my_instance"
}

module "s3" {
  source = "./modules/s3_module"
}
```

### EC2 child module

`modules/my_instance/main.tf`:

```hcl
resource "aws_instance" "one" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name = var.instance_name
  }
}
```

### S3 child module

`modules/s3_module/main.tf`:

```hcl
resource "aws_s3_bucket" "example" {
  bucket = var.bucket_name
}
```

### VPC child module

`modules/vpc_module/main.tf`:

```hcl
resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr

  tags = {
    Name = var.vpc_name
  }
}
```

Each module should declare its own inputs and outputs and should not hardcode globally unique names that could conflict across deployments.

---

## 27. Module Inputs and Outputs

A root module passes input values to a child module. A child module exposes selected values through outputs. The root module can then reference those outputs.

### Directory structure

```text
project/
├── main.tf
└── modules/
    └── myec2/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

Root `main.tf`:

```hcl
provider "aws" {
  region = "us-east-1"
}

module "server" {
  source = "./modules/myec2"

  ami_id        = "REPLACE_WITH_VALID_AMI_ID"
  instance_type = "t3.micro"
  instance_name = "module-server"
}

output "module_public_ip" {
  value = module.server.public_ip
}
```

Child `modules/myec2/main.tf`:

```hcl
resource "aws_instance" "one" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name = var.instance_name
  }
}
```

Child `modules/myec2/variables.tf`:

```hcl
variable "ami_id" {
  type = string
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}

variable "instance_name" {
  type    = string
  default = "module-server"
}
```

Child `modules/myec2/outputs.tf`:

```hcl
output "public_ip" {
  value = aws_instance.one.public_ip
}
```

**Remember:** The parent module passes inputs to the child module. The parent can access only values the child module exposes through outputs.

---

## 28. Public Modules

Terraform Registry modules follow a naming convention such as:

```text
terraform-<PROVIDER>-<NAME>
```

Example:

```text
terraform-aws-ec2-instance
```

A reusable module commonly contains:

```text
main.tf
variables.tf
outputs.tf
README.md
```

Use version tags such as `1.0.0`, `1.1.0` and `2.0.0` to publish releases. Pin module versions in production.

---

## 29. Terraform Graph

`terraform graph` generates a dependency graph in DOT format.

```bash
terraform graph
```

Save it:

```bash
terraform graph > graph.dot
```

Render with Graphviz if installed:

```bash
dot -Tpng graph.dot -o terraform-graph.png
```

The graph shows dependencies between Terraform objects. It is useful for understanding creation order and relationships.

---

## 30. Terraform Cloud and Remote Backend

Terraform Cloud (now part of the HCP Terraform product family) provides remote runs, remote state, team collaboration, policy controls and workflow automation depending on the plan.

### Capabilities described in the class notes

- Remote state and team collaboration.
- Private module registry.
- Policy as Code with Sentinel.
- Run triggers and notifications.
- Organization/team management.
- Role-based access controls.
- SSO and audit capabilities depending on plan.

### Remote backend example

```hcl
terraform {
  cloud {
    organization = "YOUR_ORGANIZATION"

    workspaces {
      name = "YOUR_WORKSPACE"
    }
  }
}
```

Authenticate and initialize:

```bash
terraform login
terraform init
terraform plan
```

`terraform login` stores a user token in the local Terraform CLI credentials file. Protect that token.

### Older remote backend syntax from the notes

```hcl
terraform {
  backend "remote" {
    hostname     = "app.terraform.io"
    organization = "YOUR_ORGANIZATION"

    workspaces {
      name = "YOUR_WORKSPACE"
    }
  }
}
```

Use the current `cloud` block for new HCP Terraform configurations when appropriate. The legacy remote backend syntax is retained here to explain the classroom example.

---

## 31. Terraform Functions

Terraform functions transform and combine values inside expressions.

Test expressions interactively:

```bash
terraform console
```

Examples:

```hcl
# String
upper("devops")

# Number
max(10, 20, 30)

# Collection
length(["dev", "test", "prod"])

# Lookup
lookup({ env = "dev", team = "platform" }, "env", "unknown")

# Filesystem
file("${path.module}/user-data.sh")

# Encoding
base64encode("hello")
```

Common function categories include:

- String functions
- Numeric functions
- Collection functions
- Filesystem functions
- Encoding functions
- Date/time functions
- Type conversion functions

Official reference: [Terraform Functions](https://developer.hashicorp.com/terraform/language/functions).

---

## 32. Managing Secrets

### Common real-world problems

- AWS access keys hardcoded in `.tf` files.
- Database passwords committed to GitHub.
- Long-lived credentials leaked in CI/CD logs.
- Sensitive values exposed in state or plan files.

### Security practices

1. Do not store secrets in plain text in source code.
2. Mark sensitive input/output values with `sensitive = true`.
3. Use environment variables or secure CI/CD secret stores.
4. Use a secrets manager such as HashiCorp Vault or AWS Secrets Manager.
5. Prefer short-lived credentials and workload identity/role-based authentication.
6. Restrict access to state and plan files.

Example:

```hcl
variable "db_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}
```

**Important:** `sensitive = true` hides values in normal CLI output where supported; it does not automatically remove the value from Terraform state. State must still be protected.

---

## 33. HashiCorp Vault Integration

### What is Vault?

HashiCorp Vault is a secrets management tool used to store, control access to and distribute sensitive data such as tokens, passwords, certificates and encryption keys.

### Why Terraform + Vault?

Terraform can retrieve secrets dynamically from Vault instead of hardcoding them in configuration files.

### Vault lab — important security warning

The source notes use `vault server -dev`. Development mode is for local testing only. It is insecure, uses an in-memory storage model and must not be exposed publicly. Do not use development mode for production.

### Step 1 — Install Vault

Use the official installation instructions for the operating system. The original notes use an Ubuntu package repository installation.

### Step 2 — Start a local development server (lab only)

```bash
vault server -dev
```

In another terminal:

```bash
export VAULT_ADDR="http://127.0.0.1:8200"
export VAULT_TOKEN="DEV_MODE_TOKEN_FROM_VAULT_OUTPUT"

vault status
```

Never use a development token or dev-mode server for production.

### Step 3 — Enable a KV secrets engine

For a KV v2 engine at path `secret`:

```bash
vault secrets enable -path=secret kv-v2
vault secrets list
```

Store a demo secret:

```bash
vault kv put secret/myapp \
  username="appuser" \
  password="DEMO-ONLY-PASSWORD"
```

Read:

```bash
vault kv get secret/myapp
vault kv get -field=password secret/myapp
```

Update:

```bash
vault kv put secret/myapp \
  username="appuser" \
  password="ROTATED-DEMO-PASSWORD"
```

Delete the secret's latest version:

```bash
vault kv delete secret/myapp
```

### AWS secrets engine — concept from the notes

Vault can use its AWS secrets engine to generate AWS credentials. Configure the engine with a tightly scoped IAM identity and role/policy. Do not place long-lived root access keys in shell history or source files.

The original lab uses commands in this pattern:

```bash
vault secrets enable -path=aws aws

# Configure credentials securely; do not paste real keys into shared notes.
vault write aws/config/root \
  access_key="REPLACE_SECURELY" \
  secret_key="REPLACE_SECURELY" \
  region="us-east-1"
```

Then define a Vault role with a narrowly scoped IAM policy and request credentials:

```bash
vault read aws/creds/terraform-role
```

The exact role configuration depends on the AWS secrets engine credential type and Vault version. Follow the current Vault AWS secrets engine documentation.

### Database secrets engine — PostgreSQL lab concept

Vault's database secrets engine can generate dynamic database credentials with a lease duration.

High-level workflow:

1. Start PostgreSQL in a lab environment.
2. Enable Vault's database secrets engine.
3. Configure Vault's database connection.
4. Create a Vault database role with creation and revocation statements.
5. Request dynamic credentials.
6. Observe lease renewal and expiration.

Enable engine:

```bash
vault secrets enable database
```

Example connection configuration (adapt host, user and password to the actual Vault-to-PostgreSQL network path):

```bash
vault write database/config/postgres \
  plugin_name=postgresql-database-plugin \
  connection_url="postgresql://{{username}}:{{password}}@POSTGRES_HOST:5432/appdb?sslmode=disable" \
  allowed_roles="app-readonly" \
  username="vaultadmin" \
  password="LAB_ONLY_PASSWORD"
```

Example role concept:

```bash
vault write database/roles/app-readonly \
  db_name=postgres \
  creation_statements="CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}'; GRANT app_readonly TO \"{{name}}\";" \
  revocation_statements="REVOKE app_readonly FROM \"{{name}}\"; DROP ROLE IF EXISTS \"{{name}}\";" \
  default_ttl="1h" \
  max_ttl="24h"
```

Request credentials:

```bash
vault read database/creds/app-readonly
```

### What happens after a one-hour lease?

- Before expiry: The application uses the issued credentials.
- Renewal: If renewable and permitted, the client may renew the lease.
- Expiry/revocation: Vault runs the configured revocation behavior.
- Next request: Vault can issue a new set of dynamic credentials.

**Production note:** Use TLS, production storage, proper Vault authentication, policies, audit devices and secure database networking. Do not use demo passwords or `sslmode=disable` in production.

---

## 34. Provisioners

Provisioners run scripts or commands as part of resource creation/destruction workflows. They should generally be a last resort; prefer cloud-init/user data, configuration management or purpose-built provider resources when possible.

### 34.1 local-exec

`local-exec` runs a command on the machine where Terraform is executing.

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "three" {
  ami           = "REPLACE_WITH_VALID_AMI_ID"
  instance_type = "t3.micro"

  tags = {
    Name = "abc-server"
  }

  provisioner "local-exec" {
    command = "echo Terraform created the instance"
  }
}
```

### 34.2 remote-exec

`remote-exec` connects to a remote machine and executes commands there. It requires a connection configuration and network/SSH access.

```hcl
resource "aws_instance" "one" {
  ami           = "REPLACE_WITH_VALID_AMI_ID"
  instance_type = "t3.micro"
  key_name      = "YOUR_KEY_PAIR"

  tags = {
    Name = "raham-instance"
  }

  provisioner "remote-exec" {
    inline = [
      "sudo yum install -y httpd",
      "sudo systemctl enable --now httpd"
    ]

    connection {
      type        = "ssh"
      user        = "ec2-user"
      private_key = file("~/.ssh/YOUR_PRIVATE_KEY")
      host        = self.public_ip
    }
  }
}
```

**Caution:** Do not commit private keys. Avoid public SSH access where possible. Consider SSM Session Manager, cloud-init or configuration-management tools.

### 34.3 user_data / file provisioner concepts

For first-boot configuration on EC2, user data is often simpler than remote-exec.

Example script `apache.sh`:

```bash
#!/bin/bash
set -e

dnf install -y httpd
systemctl enable --now httpd
```

Terraform:

```hcl
resource "aws_instance" "web" {
  ami           = "REPLACE_WITH_VALID_AMI_ID"
  instance_type = "t3.micro"
  user_data     = file("${path.module}/apache.sh")

  tags = {
    Name = "web-server"
  }
}
```

Use the package manager appropriate to the AMI. Amazon Linux 2023 commonly uses `dnf`; older Amazon Linux releases commonly use `yum`.

### 34.4 File provisioner

The file provisioner copies a file from the machine running Terraform to a remote resource using a supported connection.

Use it only when necessary. For repeatable application deployment, prefer an image, artifact store, configuration-management tool or cloud-native bootstrap process.

---

## 35. Data Sources and Variable Validation

### Data source

A data source reads information about an existing object rather than creating it.

Example: find the latest Amazon Linux 2023 AMI published by Amazon.

```hcl
provider "aws" {
  region = "us-east-1"
}

data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-kernel-6.1-x86_64"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

resource "aws_instance" "app_server" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = var.instance_type
}
```

### Variable validation

```hcl
variable "instance_type" {
  type        = string
  description = "EC2 instance type"
  default     = "t3.micro"

  validation {
    condition = contains(
      ["t3.micro", "t3.small", "m5.large"],
      var.instance_type
    )

    error_message = "Choose t3.micro, t3.small or m5.large."
  }
}
```

Validation prevents unsupported values from proceeding through the configuration.

---

## 36. Provision Azure with Terraform

### Step 1 — Install Azure CLI

Windows:

```powershell
winget install --exact --id Microsoft.AzureCLI
```

### Step 2 — Authenticate

```bash
az login
```

For a device-code flow:

```bash
az login --use-device-code
```

Use an identity with the minimum required Azure permissions.

### Step 3 — Configure the Azure provider

The source notes use the AzureRM provider:

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
}
```

### Step 4 — Create resource group, network and subnet

```hcl
resource "azurerm_resource_group" "example" {
  name     = "raham-resources"
  location = "West Europe"
}

resource "azurerm_virtual_network" "main" {
  name                = "raham-network"
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
}

resource "azurerm_subnet" "internal" {
  name                 = "internal"
  resource_group_name  = azurerm_resource_group.example.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.2.0/24"]
}
```

### Step 5 — Create a network interface

```hcl
resource "azurerm_network_interface" "main" {
  name                = "raham-nic"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = azurerm_subnet.internal.id
    private_ip_address_allocation = "Dynamic"
  }
}
```

### Step 6 — Create a storage account

Storage account names must be globally unique, lowercase and meet Azure naming constraints.

```hcl
resource "azurerm_storage_account" "example" {
  name                     = "rahamdemosaformc123"
  resource_group_name      = azurerm_resource_group.example.name
  location                 = azurerm_resource_group.example.location
  account_tier             = "Standard"
  account_replication_type = "GRS"

  tags = {
    environment = "staging"
  }
}
```

### Step 7 — Initialize, plan and apply

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
```

**VM note:** The source notes contain a legacy `azurerm_virtual_machine` example with a hardcoded admin password. Do not use that password. For new Azure deployments, prefer current AzureRM VM resources (for example, Linux virtual machine resources), SSH key authentication, managed identities and current provider documentation.

---

## 37. Provision GCP with Terraform

### Step 1 — Install Google Cloud CLI

Use the official Google Cloud CLI installation guide for your operating system.

Windows installer example from the source notes:

```powershell
(New-Object Net.WebClient).DownloadFile(
  "https://dl.google.com/dl/cloudsdk/channels/rapid/GoogleCloudSDKInstaller.exe",
  "$env:Temp\GoogleCloudSDKInstaller.exe"
)

& $env:Temp\GoogleCloudSDKInstaller.exe
```

### Step 2 — Authenticate

```bash
gcloud init
gcloud auth application-default login
```

For production automation, prefer workload identity federation or an appropriately scoped service account rather than a developer's personal login.

### Step 3 — Configure the Google provider

```hcl
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 6.0"
    }
  }
}

provider "google" {
  project = "YOUR_GCP_PROJECT_ID"
  region  = "europe-west1"
}
```

### Step 4 — Create a Cloud Storage bucket

```hcl
resource "google_storage_bucket" "static_site" {
  name     = "YOUR_GLOBALLY_UNIQUE_BUCKET_NAME"
  location = "EU"

  uniform_bucket_level_access = true

  versioning {
    enabled = true
  }
}
```

### Step 5 — Initialize and deploy

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
```

---

## 38. OpenTofu

### What is OpenTofu?

OpenTofu is an open-source Infrastructure as Code tool that originated as a fork of Terraform. It aims to provide a community-driven, open-source alternative with broad compatibility for Terraform-style configurations.

### High-level comparison

| Area | Terraform | OpenTofu |
|---|---|---|
| License/model | Current licensing is governed by HashiCorp's Business Source License for newer releases; earlier releases used MPL 2.0 | Open-source project under the Linux Foundation |
| Ecosystem | Large provider and module ecosystem | Designed for broad Terraform compatibility |
| Hosted platform | HCP Terraform | OpenTofu-compatible workflows and third-party platforms |
| CLI | `terraform` | `tofu` |

Avoid assuming one tool has universally more providers or features. Check compatibility for the exact provider, module, state format and version you use.

### Install on Windows

```powershell
winget install --exact --id OpenTofu.Tofu
tofu version
```

### Linux installation

Use the current official OpenTofu installation instructions for your distribution and architecture. The original notes used an old release-candidate ZIP; do not use that old release for new installations.

### Common commands

```bash
tofu version
tofu init
tofu fmt -recursive
tofu validate
tofu plan
tofu apply
tofu destroy
```

### Migration from Terraform to OpenTofu

1. Back up configuration, state and lock files.
2. Record Terraform and provider versions.
3. Review OpenTofu compatibility and migration documentation.
4. Install a supported OpenTofu release.
5. Test initialization and planning against a copy of the state first.
6. Review the plan carefully before applying.
7. Keep a rollback path.

Never test a migration directly against production state without a verified backup and recovery plan.

---

## 39. Terraformer — Import Existing Infrastructure

### What is Terraformer?

Terraformer is a tool that can discover existing cloud resources and generate Terraform configuration/state representations for supported resource types.

It can help bootstrap IaC for infrastructure that was created manually.

### Install Terraform

Use the current official Terraform installation instructions for your OS. The source notes use the HashiCorp RPM repository on Amazon Linux.

### Install Terraformer

The original notes use a historical binary release. Verify the current maintained release, supported providers and compatibility before installing.

### Example import command from the notes

```bash
terraformer import aws \
  --resources=sg,ec2_instance,elb \
  --regions=us-east-1
```

The exact resource type identifiers supported by Terraformer depend on its version/provider implementation.

### Inspect generated files

1. Review generated Terraform files.
2. Check resource references and dependencies.
3. Replace hardcoded values where appropriate.
4. Initialize the provider.
5. Review/import state carefully.
6. Run a plan and ensure it does not propose unexpected replacement or deletion.

A generated configuration is a starting point, not production-ready IaC.

---

## 40. Terrascan — IaC Security Scanning

### What is Terrascan?

Terrascan is an Infrastructure as Code security scanner. It analyzes IaC configurations for security vulnerabilities, misconfigurations and policy/compliance violations.

### Capabilities described in the notes

- Integrates into CI/CD pipelines and developer workflows.
- Uses predefined security/compliance policies.
- Supports multiple cloud providers.
- Generates reports of policy violations.
- Can scan supported IaC and Kubernetes configuration formats.

### Install

Use the current official Tenable Terrascan release and installation documentation. The original notes use a GitHub release download pattern; verify the asset name and checksum for your architecture.

### Commands

```bash
terrascan version
terrascan init
terrascan scan
```

### Example: insecure vs improved EC2 configuration

Basic example:

```hcl
resource "aws_instance" "example" {
  ami           = "REPLACE_WITH_VALID_AMI_ID"
  instance_type = "t3.micro"
}
```

Improved example:

```hcl
resource "aws_instance" "example" {
  ami           = "REPLACE_WITH_VALID_AMI_ID"
  instance_type = "t3.micro"

  monitoring = true

  metadata_options {
    http_endpoint = "enabled"
    http_tokens   = "required"
  }

  tags = {
    Name = "secure-example"
  }
}
```

The original notes disabled the metadata endpoint. In many environments, enabling IMDSv2 and requiring tokens (`http_tokens = "required"`) is a more practical hardening approach than disabling instance metadata entirely. Disable the endpoint only if the workload does not need it and the design supports that choice.

---

## 41. Production Best Practices and Corrections

- Store Terraform state remotely for team workflows and protect it as sensitive data.
- Enable S3 versioning, encryption and public-access blocking for an S3 state bucket.
- Use backend locking. For current Terraform S3 backends, prefer native `use_lockfile = true` when supported; check version-specific guidance.
- Do not force-unlock unless you have confirmed the lock is stale and no Terraform operation is running.
- Back up state before migration or advanced state commands.
- Use `terraform plan` and review changes before applying.
- Commit `.terraform.lock.hcl` to keep provider selections consistent.
- Pin provider and module versions.
- Use modules to standardize infrastructure.
- Use separate state/backends and access boundaries for production isolation.
- Do not assume workspaces alone provide security isolation.
- Never commit `.tfstate`, private keys, credentials or real secret-bearing tfvars files.
- `sensitive = true` masks CLI output but does not remove values from state.
- Prefer IAM roles/workload identity over long-lived cloud access keys.
- Avoid provisioners when cloud-init, user data, provider resources or configuration management can do the job.
- Use SSH key authentication or managed access; never hardcode administrator passwords.
- Validate generated Terraform from Terraformer before importing/applying.
- Run IaC security scans in CI/CD and review exceptions.
- Test Terraform/OpenTofu migrations using copies of state and configuration.
- Review cloud costs and destroy temporary lab resources when finished.

---

## 🔗 Official References

- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [Terraform language](https://developer.hashicorp.com/terraform/language)
- [Terraform state](https://developer.hashicorp.com/terraform/language/state)
- [Terraform backends](https://developer.hashicorp.com/terraform/language/backend)
- [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [Terraform providers](https://registry.terraform.io/browse/providers)
- [Terraform modules](https://developer.hashicorp.com/terraform/language/modules)
- [HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs)
- [Vault documentation](https://developer.hashicorp.com/vault/docs)
- [OpenTofu documentation](https://opentofu.org/docs/)
- [AzureRM provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
- [Google provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
- [AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

## 🤝 Contributing

Found an issue or want to add a practical lab? Open an issue or submit a pull request with:

- The concept and expected behavior.
- Tested Terraform/OpenTofu and provider versions.
- Tested configuration and commands.
- Expected output and troubleshooting notes.

## ⚠️ Lab Safety

- Replace placeholder AMI IDs, bucket names, project IDs, regions and resource names with valid values.
- Never paste real cloud credentials, Vault tokens, private keys or passwords into GitHub.
- Use disposable lab accounts and review costs before applying.
- Review plans before applying or destroying infrastructure.
- Keep state backups and protect remote state access.
- Do not expose Vault dev mode or management endpoints publicly.

## 📄 License

Add a repository license before redistributing these notes publicly.
