# Terraform Associate (004) Cheat Sheet

Last updated: Nov 26, 2026

## Exam snapshot

The current exam is Terraform Associate 004, which HashiCorp lists as testing Terraform 1.12. It is a one-hour exam with true/false, multiple choice and multiple answer questions. Confirm details on the [official exam page](https://developer.hashicorp.com/certifications/terraform-associate) before you book.

| # | Objective area | Where it shows up in this sheet |
| --- | --- | --- |
| 1 | Infrastructure as Code concepts and benefits | interview-questions.md |
| 2 | Terraform fundamentals: providers, state | Modules and providers; State |
| 3 | Core workflow: init, plan, apply, destroy | Core workflow commands |
| 4 | Configuration (HCL), variables, outputs, functions | HCL essentials; Meta-arguments |
| 5 | Modules | Modules and providers |
| 6 | State management | State and maintenance; State and backends |
| 7 | Maintain infrastructure: import, state CLI, logging | State and maintenance; Debugging |
| 8 | HCP Terraform and Enterprise vs Community | HCP Terraform |

The objective numbers match HashiCorp's study guide for 004 (objective 4 is HCL, objective 8 is HCP Terraform). Check the official content list for exact wording.

**New in 004 compared with 003:** 4f `depends_on` and `create_before_destroy` lifecycle rules, 4g custom conditions, 4h ephemeral values and write-only arguments, and 8c organizing HCP Terraform workspaces and projects. The exam also covers 1c (multi-cloud and hybrid workflows) and 4h secrets management with Vault. Provider-specific cloud knowledge is not required.

## Core workflow commands

The loop is write, `init`, `validate`, `plan`, `apply`, and eventually `destroy`.

| Command | What it does | Flags worth knowing |
| --- | --- | --- |
| `terraform init` | Downloads providers and modules, configures the backend, writes `.terraform/` and `.terraform.lock.hcl`. Safe to rerun. | `-upgrade` (newest allowed versions), `-reconfigure` (ignore saved backend), `-migrate-state`, `-backend-config=`, `-backend=false`, `-input=false` |
| `terraform validate` | Checks syntax and internal consistency. No cloud calls, no state. Needs init. | `-json` |
| `terraform fmt` | Rewrites files to canonical style. | `-recursive`, `-check`, `-diff`, `-list=false` |
| `terraform plan` | Compares config, state and real infrastructure, then shows proposed changes. Changes nothing. | `-out=FILE`, `-var`, `-var-file`, `-target=ADDR`, `-replace=ADDR`, `-destroy`, `-refresh-only`, `-refresh=false`, `-detailed-exitcode`, `-parallelism=N`, `-lock=false`, `-generate-config-out=FILE` |
| `terraform apply` | Creates, updates or destroys resources to match config. Prompts unless given a saved plan. | `-auto-approve`, `-replace=ADDR`, `-target=ADDR`, `-refresh-only`, `-var`, `-var-file`, `-parallelism=N` |
| `terraform destroy` | Destroys everything in state. Same as `apply -destroy`. | `-auto-approve`, `-target=ADDR` |
| `terraform show` | Prints state or a saved plan file. | `-json` |
| `terraform output` | Prints root module outputs. | `NAME`, `-json`, `-raw` |
| `terraform providers` | Shows providers required by the config. Subcommands: `lock`, `mirror`, `schema`. | |
| `terraform get` | Downloads modules only. | `-update` |
| `terraform graph` | Prints the dependency graph in DOT format. | |
| `terraform console` | Interactive prompt to test expressions against current state. | |
| `terraform test` | Runs `.tftest.hcl` tests. | |
| `terraform login` / `logout` | Stores or removes an HCP Terraform API token. | |
| `terraform version` | Shows CLI and provider versions. | |

**Exit codes for `plan -detailed-exitcode`:** 0 means no changes, 1 means error, 2 means changes present.

**Saved plans:** `terraform plan -out=tfplan` then `terraform apply tfplan` applies exactly that plan and skips the approval prompt. A plan file can contain sensitive values, so protect it.

**Deprecated:** `terraform refresh` (use `apply -refresh-only`) and `terraform taint` (use `apply -replace`). `terraform untaint` still exists.

## State and maintenance commands

| Command | What it does |
| --- | --- |
| `terraform state list [ADDR]` | Lists resources in state. |
| `terraform state show ADDR` | Shows one resource's attributes. |
| `terraform state mv SRC DEST` | Renames or moves a resource in state. Does not touch real infrastructure. |
| `terraform state rm ADDR` | Stops tracking a resource. It is not destroyed. |
| `terraform state pull` / `push` | Prints remote state to stdout / uploads a local state file. |
| `terraform state replace-provider` | Changes the provider source address recorded in state. |
| `terraform import ADDR ID` | CLI import: adds an existing resource to state. You must write the resource block yourself. |
| `terraform apply -refresh-only` | Updates state to match real infrastructure after drift. Changes no infrastructure. |
| `terraform force-unlock LOCK_ID` | Releases a stuck state lock. |
| `terraform workspace list / show / new NAME / select NAME / delete NAME` | Manages CLI workspaces. You cannot delete the workspace you are in, or `default`. |

**Config-driven alternatives (newer, preferred):**

- `import` block: declares `to` (address) and `id`. Run `terraform plan -generate-config-out=generated.tf` to draft the resource block.
- `moved` block: records a rename or move (`from`, `to`) so Terraform updates state instead of replacing the resource.
- `removed` block: removes a resource from state. With `lifecycle { destroy = false }` the real object is kept.

```hcl
moved {
  from = aws_instance.web
  to   = aws_instance.app
}

import {
  to = aws_s3_bucket.logs
  id = "my-logs-bucket"
}
```

**Remember:** import only writes state, never config. Imported resources must still be described in configuration or the next plan proposes to destroy them.

## HCL essentials

**Block types:** `terraform`, `provider`, `resource`, `data`, `variable`, `output`, `locals`, `module`, plus `moved`, `import`, `removed` and `check`.

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

variable "instance_type" {
  type        = string
  default     = "t3.micro"
  description = "EC2 size"
  sensitive   = false
  validation {
    condition     = length(var.instance_type) > 0
    error_message = "Must not be empty."
  }
}

locals {
  name = "app-${var.instance_type}"
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type
}

output "ip" {
  value     = aws_instance.web.public_ip
  sensitive = false
}
```

**Variable types:** `string`, `number`, `bool`, `list(T)`, `set(T)`, `map(T)`, `object({...})`, `tuple([...])`, `any`. A variable with no default and no value is prompted for.

**Variable precedence, lowest to highest:**

1. Default in the `variable` block
2. Environment variables `TF_VAR_name`
3. `terraform.tfvars`, then `terraform.tfvars.json`
4. `*.auto.tfvars` and `*.auto.tfvars.json` (alphabetical)
5. `-var` and `-var-file` on the command line (later flags win)

**Reference syntax:**

| You want | Write |
| --- | --- |
| Resource attribute | `aws_instance.web.id` |
| Data source attribute | `data.aws_ami.ubuntu.id` |
| Variable / local | `var.name` / `local.name` |
| Module output | `module.vpc.vpc_id` |
| Loop values | `count.index`, `each.key`, `each.value` |
| Paths and workspace | `path.module`, `path.root`, `path.cwd`, `terraform.workspace` |

**Automatically loaded:** `*.tf`, `*.tf.json`, `terraform.tfvars`, `*.auto.tfvars`. File names and order do not matter for `.tf` files. Any other `.tfvars` file needs `-var-file`.

**Newer features that may appear:** ephemeral values and resources (not stored in state or plan files), write-only arguments, and `terraform test`.

## Meta-arguments, expressions and functions

**Meta-arguments:** `depends_on`, `count`, `for_each`, `provider`, `lifecycle`.

| Feature | Key facts |
| --- | --- |
| `count` | Creates N instances addressed by index (`aws_x.a[0]`). Removing a middle item shifts later indexes and can recreate resources. |
| `for_each` | Takes a map or a set of strings. Instances are addressed by key (`aws_x.a["web"]`). Keys must be known at plan time. Cannot be combined with `count` on one block. |
| `depends_on` | Explicit dependency for hidden relationships. Implicit dependencies come from references and are preferred. |
| `provider` | Selects an aliased provider, e.g. `provider = aws.west`. |
| `lifecycle` | `create_before_destroy`, `prevent_destroy`, `ignore_changes`, `replace_triggered_by`, `precondition`, `postcondition`. |
| `dynamic` block | Generates repeated nested blocks from a collection. Uses `for_each` and `content`. |
| Provisioners | Last resort. `local-exec`, `remote-exec`, `file`. `when = destroy` runs on destroy. `on_failure = continue` ignores errors. A failed provisioner marks the resource tainted. |
| `terraform_data` | Built-in resource that replaces `null_resource`. |

**Expressions:**

- Conditional: `var.env == "prod" ? 3 : 1`
- For expression: `[for s in var.names : upper(s)]` or `{for k, v in var.map : k => v}`
- Splat: `aws_instance.web[*].id`
- String interpolation: `"web-${var.env}"`

**Functions to recognise:**

| Area | Functions |
| --- | --- |
| Collections | `length`, `lookup`, `element`, `concat`, `merge`, `flatten`, `keys`, `values`, `contains`, `distinct`, `zipmap`, `slice` |
| Type conversion | `toset`, `tolist`, `tomap`, `tostring`, `tonumber` |
| Strings | `join`, `split`, `format`, `replace`, `upper`, `lower`, `trim`, `substr` |
| Files and encoding | `file`, `templatefile`, `jsonencode`, `jsondecode`, `base64encode`, `yamldecode` |
| Numeric | `min`, `max`, `ceil`, `floor` |
| Network | `cidrsubnet`, `cidrhost` |
| Safety | `try`, `can`, `coalesce`, `sensitive`, `nonsensitive` |
| Misc | `timestamp`, `uuid` |

There are no user-defined functions. Test any expression with `terraform console`.

**Data sources** (`data` blocks) are read-only lookups of existing objects. They never create or change anything.

**Custom conditions (objective 4g):** three tools validate configuration.

- `validation` block inside a `variable`: checks input values.
- `precondition` and `postcondition` inside a resource, data source or output `lifecycle`/block: check assumptions before and results after. A failure stops the run.
- `check` block: runs assertions after apply and only warns. It does not block.

```hcl
resource "aws_instance" "web" {
  ami           = var.ami
  instance_type = "t3.micro"
  lifecycle {
    precondition {
      condition     = var.ami != ""
      error_message = "AMI must be set."
    }
  }
}
```

**Ephemeral values (objective 4h):** ephemeral variables, outputs and resources exist only during a run and are never written to state or plan files. Write-only arguments accept a value without storing it. Both exist to keep secrets out of state.

## Modules and providers

**Modules:** a module is any directory of `.tf` files. The directory you run Terraform in is the root module; modules it calls are child modules.

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"
  cidr    = var.cidr
}
```

| Source type | Example | `version` allowed? |
| --- | --- | --- |
| Local path | `./modules/vpc` | No |
| Terraform Registry (public or private) | `hashicorp/consul/aws` | Yes |
| GitHub | `github.com/org/repo` | No (use `?ref=`) |
| Generic Git | `git::https://example.com/repo.git?ref=v1.2.0` | No (use `?ref=`) |
| HTTP, S3, GCS | `s3::https://...` | No |

- Inputs are the child's variables. Outputs are read as `module.NAME.OUTPUT`.
- A child module cannot read the parent's variables or resources directly. Pass values in and out.
- Modules support `count`, `for_each` and `depends_on`.
- Run `terraform init` (or `get`) after adding or changing a module source.
- Standard layout: `main.tf`, `variables.tf`, `outputs.tf`, `README`. Registry module repos are named `terraform-<PROVIDER>-<NAME>`.

**Providers:** plugins that Terraform core talks to over RPC. Core reads config, builds the dependency graph and manages state. Providers implement the API calls.

- Source address format is `[hostname/]namespace/type`, such as `hashicorp/aws`. The default hostname is `registry.terraform.io`.
- Tiers on the registry: Official, Partner, Community.
- Multiple configurations of one provider use `alias`. Select with `provider = aws.west`.
- Child modules inherit default provider configs. Pass aliased ones with `providers = { aws = aws.west }`.
- Authenticate through provider arguments or environment variables. Never hardcode credentials.

**Version constraints:**

| Operator | Meaning |
| --- | --- |
| `=` or bare version | Exactly this version |
| `!=` | Anything except this version |
| `>`, `>=`, `<`, `<=` | Comparison |
| `~> 5.1` | `>= 5.1` and `< 6.0` |
| `~> 5.1.2` | `>= 5.1.2` and `< 5.2.0` |

**Lock file:** `.terraform.lock.hcl` records exact provider versions and checksums. Commit it to version control. `terraform init -upgrade` updates it within your constraints. `required_version` constrains the Terraform CLI itself.

## State, backends and secrets

**Why state exists:** it maps config to real resources, stores metadata and attribute values, speeds up planning on large estates, and lets teams share one source of truth. It is JSON. Never edit it by hand. Use `terraform state` commands.

**Backends:**

- Default is local: `terraform.tfstate` plus `terraform.tfstate.backup`.
- Remote options include S3, azurerm, gcs, consul, http, and HCP Terraform (`cloud` block).
- S3 locking uses a DynamoDB table in older setups. Newer Terraform versions can lock with S3 itself (`use_lockfile`).
- Backend blocks cannot use variables, locals or resource references. Use partial configuration with `terraform init -backend-config=...` instead.
- Changing the backend requires `terraform init`. Use `-migrate-state` to copy existing state or `-reconfigure` to start fresh.

**S3 locking update:** native S3 locking (`use_lockfile = true`) is available from Terraform 1.10. The `dynamodb_table` argument is deprecated and will be removed in a future minor version, per the [S3 backend docs](https://developer.hashicorp.com/Terraform/language/settings/backends/s3).

```hcl
terraform {
  backend "s3" {
    bucket = "my-tf-state"
    key    = "prod/terraform.tfstate"
    region = "us-east-1"
  }
}
```

**Locking:** state is locked automatically during operations that write it, if the backend supports it. `-lock=false` skips locking. `force-unlock` clears a stuck lock.

**Drift:** changes made outside Terraform. `plan` refreshes by default and proposes to revert drift. Use `apply -refresh-only` to accept real-world values into state instead.

**Workspaces (CLI):**

- Same configuration and backend, separate state per workspace. Starts with `default`.
- Reference the name with `terraform.workspace`.
- Not strong isolation: same code, same credentials. Use separate directories or accounts for prod and dev.
- HCP Terraform workspaces are different: each holds its own variables, state, permissions and run history.

**Sensitive data:**

- `sensitive = true` hides values in CLI output only. They are still plaintext in state and plan files.
- Protect state: encrypted remote backend, tight access control, never commit `.tfstate` to Git.
- Supply secrets through environment variables (`TF_VAR_...`), a secrets manager such as Vault, or HCP Terraform sensitive variables.
- Use `terraform_remote_state` to read another configuration's outputs.
- Vault: the Vault provider can read secrets into a configuration, but values read as ordinary data still land in state. Ephemeral values and write-only arguments avoid that.

**Dependencies and parallelism:** Terraform builds a graph from references (implicit) and `depends_on` (explicit). Independent resources run in parallel, 10 at a time by default (`-parallelism`).

## HCP Terraform and Enterprise

The 004 exam expects you to tell HCP Terraform, Terraform Enterprise and Community edition apart.

| Edition | What it is |
| --- | --- |
| Terraform Community | Free open-source CLI. Local runs, you manage state and credentials. |
| HCP Terraform | HashiCorp-hosted SaaS. Remote state, remote runs, collaboration, governance. |
| Terraform Enterprise | Self-hosted version of the same platform for private or regulated environments. |

**Features to know:**

- Remote state storage with encryption, versioning and locking
- Remote plan and apply execution, with run history and logs
- Workspaces, projects and teams with role-based permissions
- Variables per workspace, plus variable sets shared across workspaces. Variables can be Terraform or environment type, and sensitive
- Private registry for modules and providers
- Policy as code with Sentinel or OPA, run between plan and apply
- Cost estimation, run tasks, drift detection and health assessments
- SSO, audit logging and agents for private networks
- Many governance features need paid tiers, so check the current pricing page

**Three workflows:**

1. **VCS-driven:** a commit or pull request triggers a run. Pull requests produce speculative plans.
2. **CLI-driven:** run `terraform plan` or `apply` locally, execution happens remotely.
3. **API-driven:** other tooling calls the HCP Terraform API.

**Connecting the CLI:** run `terraform login`, then add a `cloud` block.

```hcl
terraform {
  cloud {
    organization = "my-org"
    workspaces {
      name = "prod-network"
    }
  }
}
```

**Run order:** plan, then policy checks and cost estimate, then apply (after approval unless auto-apply is on).

**Also named in objective 8:**

- **Run triggers:** a successful run in one workspace queues a run in another.
- **Projects:** group workspaces to share permissions and settings.
- **Variable sets:** define variables once and apply them to many workspaces or projects.
- **Explorer, health assessments, drift detection:** visibility into workspaces and out-of-band changes.
- **Change requests:** ask a workspace owner to act on a finding.
- **Dynamic credentials:** short-lived provider credentials instead of stored keys.
- **Migrating to HCP Terraform:** add a `cloud` block, then run `terraform init` to move state.

## Debugging, environment variables and exam traps

**Logging:** set `TF_LOG` to `TRACE`, `DEBUG`, `INFO`, `WARN` or `ERROR` (TRACE is most verbose). `TF_LOG_PATH=file.log` writes to a file. `TF_LOG_CORE` and `TF_LOG_PROVIDER` set levels separately.

| Variable | Purpose |
| --- | --- |
| `TF_VAR_name` | Sets input variable `name` |
| `TF_LOG`, `TF_LOG_PATH` | Debug logging |
| `TF_INPUT=0` | Disables interactive prompts |
| `TF_WORKSPACE` | Selects a workspace |
| `TF_CLI_ARGS`, `TF_CLI_ARGS_plan` | Extra CLI arguments |
| `TF_DATA_DIR` | Moves the `.terraform` directory |
| `TF_IN_AUTOMATION` | Tones down next-step hints in output |
| `TF_CLI_CONFIG_FILE` | Path to the CLI config file |

**Common traps:**

- `terraform validate` needs `init` first, makes no remote calls, and cannot catch every runtime error.
- `plan` never changes infrastructure, but it does refresh state in memory unless `-refresh=false`.
- `state rm` stops tracking a resource. It does not destroy it.
- Deleting a resource block and applying destroys the real resource.
- A failed apply does not roll back. Resources already created stay, and are recorded in state.
- `-target` is for exceptions, not routine use.
- `.terraform/` and `*.tfstate` stay out of Git. `.terraform.lock.hcl` goes in.
- `count` and `for_each` cannot be used together on one block.
- `version` works only for registry modules. Git and local modules use `?ref=` or nothing.
- Backend config cannot reference variables.
- `sensitive = true` does not encrypt state.
- Provisioners are a last resort. Prefer user data, images or config management.
- `terraform destroy` removes only what is tracked in state.
- A data source never creates infrastructure.
- Multi-cloud works by declaring multiple providers in one configuration.
- `taint` and `refresh` are deprecated. Know their replacements: `-replace` and `-refresh-only`.
- `terraform init` is idempotent and safe to rerun.
