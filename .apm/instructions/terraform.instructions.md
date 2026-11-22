---
alwaysApply: false
applyTo: "**/*.tf,**/*.tf.*,**/*.tofu,**/*.tofu.*,**/*.tfvars,**/*.tfvars.*"
description: Terraform / OpenTofu conventions
globs: ["**/*.tf", "**/*.tf.*", "**/*.tofu", "**/*.tofu.*", "**/*.tfvars", "**/*.tfvars.*"]
paths: ["**/*.tf", "**/*.tf.*", "**/*.tofu", "**/*.tofu.*", "**/*.tfvars", "**/*.tfvars.*"]
trigger: glob
---

# Terraform / OpenTofu

Follow the [**Terraform** style guide](https://developer.hashicorp.com/terraform/language/style) alongside these rules, which override it on any conflict.

## Module file layout

- Give a root module `versions.tf`, `providers.tf`, `variables.tf`, `main.tf` and `outputs.tf`.
- Give a child module the same set minus `providers.tf`, since it inherits provider config from its caller.
- Declare `required_providers` in a child module's `versions.tf`.
- Add `data_and_locals.tf` (not `locals.tf`) only when data sources and locals together take more lines than the resources in `main.tf`, and keep them in `main.tf` otherwise.
- Put import blocks in `imports.tf`.

## Naming and order

- Label the single resource of a type in a module `"default"`.
- Put `count` or `for_each` first in every block, then `source` in a module block, then the remaining args alphabetically.

## Providers

- Add the registry doc URL as a comment above each `provider` block.
- Pin `required_version` and every provider `version` in `versions.tf`.

## Variables and outputs

- Give every `variable` a `type` and a `description`, in the order `type`, `default`, `description`, then the optional `nullable`, `sensitive`, `validation`.
- Give every `output` a `description`.
- Mark sensitive inputs `sensitive = true`.
- Take account IDs, regions, CIDR blocks and domain names from variables.

## Example

A root module, split across the standard files.

`versions.tf`:

```hcl
terraform {
  required_version = "1.9.5"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "5.60.0"
    }
  }
}
```

`providers.tf`:

```hcl
# https://registry.terraform.io/providers/hashicorp/aws/latest/docs
provider "aws" {
  region = var.region
}
```

`variables.tf`:

```hcl
variable "region" {
  type        = string
  description = "AWS region hosting the module's resources."
}

variable "subnet_cidrs" {
  type        = map(string)
  default     = {}
  description = "CIDR block per subnet name."
  nullable    = false
}
```

`main.tf`:

```hcl
module "network" {
  source = "./modules/network"

  region       = var.region
  subnet_cidrs = var.subnet_cidrs
}

resource "aws_subnet" "default" {
  for_each = var.subnet_cidrs

  availability_zone = each.key
  cidr_block        = each.value
  vpc_id            = module.network.vpc_id
}
```

`outputs.tf`:

```hcl
output "subnet_ids" {
  description = "Subnet ID per subnet name."
  value       = { for k, v in aws_subnet.default : k => v.id }
}
```
