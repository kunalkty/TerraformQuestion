# Terraform Practice Test 1 — Answer Key

57 questions · correct answers with explanations

## Contents

[Q1](#question-1) · [Q2](#question-2) · [Q3](#question-3) · [Q4](#question-4) · [Q5](#question-5) · [Q6](#question-6) · [Q7](#question-7) · [Q8](#question-8) · [Q9](#question-9) · [Q10](#question-10) · [Q11](#question-11) · [Q12](#question-12) · [Q13](#question-13) · [Q14](#question-14) · [Q15](#question-15) · [Q16](#question-16) · [Q17](#question-17) · [Q18](#question-18) · [Q19](#question-19) · [Q20](#question-20) · [Q21](#question-21) · [Q22](#question-22) · [Q23](#question-23) · [Q24](#question-24) · [Q25](#question-25) · [Q26](#question-26) · [Q27](#question-27) · [Q28](#question-28) · [Q29](#question-29) · [Q30](#question-30) · [Q31](#question-31) · [Q32](#question-32) · [Q33](#question-33) · [Q34](#question-34) · [Q35](#question-35) · [Q36](#question-36) · [Q37](#question-37) · [Q38](#question-38) · [Q39](#question-39) · [Q40](#question-40) · [Q41](#question-41) · [Q42](#question-42) · [Q43](#question-43) · [Q44](#question-44) · [Q45](#question-45) · [Q46](#question-46) · [Q47](#question-47) · [Q48](#question-48) · [Q49](#question-49) · [Q50](#question-50) · [Q51](#question-51) · [Q52](#question-52) · [Q53](#question-53) · [Q54](#question-54) · [Q55](#question-55) · [Q56](#question-56) · [Q57](#question-57)

---

## Question 1

`CLI Commands`

A junior engineer asks whether terraform apply always requires running terraform plan as a separate command first.

What is the correct answer?

**✅ Correct answer:**

> **No, terraform apply can generate its own plan when no saved plan is provided.**

When no saved plan is provided, terraform apply creates a plan and asks for approval before making changes.

**Explanation**

terraform apply can be run directly. In that case, Terraform generates a plan internally, presents the proposed actions, and applies them after approval unless auto-approve is used.

[↑ Back to top](#contents)

---

## Question 2

`State Management`

A cloud resource must remain running, but Terraform should stop managing it.

Which command removes only the state association?

**✅ Correct answer:**

> **terraform state rm resource_address**

terraform state rm detaches the object from state without deleting it.

**Explanation**

terraform state rm removes an object from Terraform state while leaving the infrastructure object untouched.

[↑ Back to top](#contents)

---

## Question 3

`State Management`

What does state locking primarily protect against?

**✅ Correct answer:**

> **Concurrent writes to Terraform state**

State locking prevents overlapping operations from modifying the same state.

**Explanation**

State locking serializes state modifications and helps prevent race conditions in team environments.

[↑ Back to top](#contents)

---

## Question 4

`CLI Commands`

Which command displays detailed attributes for one object tracked in Terraform state?

**✅ Correct answer:**

> **terraform state show resource_address**

terraform state show displays detailed attributes for one state object.

**Explanation**

terraform state show is used to inspect the stored attributes of a specific managed object.

[↑ Back to top](#contents)

---

## Question 5

`Providers`

A developer updates the required provider version constraint in a Terraform configuration and wants Terraform to install the newest compatible provider version.

Which command should be used?

**✅ Correct answer:**

> **terraform init -upgrade**

terraform init -upgrade reinitializes the working directory and installs newer provider versions that match the constraints.

**Explanation**

When provider constraints change, terraform init -upgrade asks Terraform to ignore previously selected versions when possible and install newer compatible provider packages.

[↑ Back to top](#contents)

---

## Question 6

`Terraform Basics`

Which benefits are directly associated with Infrastructure as Code? (Choose two.)

**✅ Correct answers:**

> **Configuration can be version controlled.**

IaC allows infrastructure definitions to be tracked and reviewed.

> **Proposed changes can be reviewed before execution.**

Terraform plan enables review before apply.

**Explanation**

Infrastructure as Code improves repeatability, reviewability, collaboration, and auditability, but it does not guarantee lower cost or zero downtime.

[↑ Back to top](#contents)

---

## Question 7

`CLI Commands`

A team runs terraform destroy with no target flags. What should they expect before destruction begins?

**✅ Correct answer:**

> **Terraform asks for confirmation unless auto approval is used**

Terraform normally prompts before destroying all managed resources.

**Explanation**

terraform destroy without special flags plans destruction of all managed resources in the current context and normally asks for confirmation.

[↑ Back to top](#contents)

---

## Question 8

`CLI Commands`

An administrator needs to inspect all recorded attributes of a specific resource that Terraform already manages.

Which command should be used?

**✅ Correct answer:**

> **terraform state show**

terraform state show displays the attributes stored in state for a specific resource address.

**Explanation**

terraform state show is used to inspect a specific object recorded in Terraform state. It is useful when outputs were not defined but you need to read attributes such as IDs, IP addresses, or provider-specific fields.

[↑ Back to top](#contents)

---

## Question 9

`Modules`

A company wants to store reusable Terraform modules privately.

Which module sources can be private? (Choose two.)

**✅ Correct answers:**

> **A private GitHub repository**

A private GitHub repository can be used with authentication.

> **An internally hosted Git service**

An internal Git service can restrict module access to the organization.

**Explanation**

Private modules can be stored in authenticated private repositories or internal version-control systems.

[↑ Back to top](#contents)

---

## Question 10

`Modules`

A Terraform project uses several remote modules from the Terraform Registry. A developer clones the repository on a new workstation.

Which command downloads the required modules and prepares the working directory?

**✅ Correct answer:**

> **terraform init**

terraform init downloads remote modules, installs providers, and initializes backend settings.

**Explanation**

terraform init prepares a Terraform working directory. It downloads referenced modules, installs required provider plugins, and initializes the configured backend before planning or applying changes.

[↑ Back to top](#contents)

---

## Question 11

`Terraform Basics`

Which sequence represents the minimal Terraform workflow for creating new infrastructure from a fresh configuration directory?

**✅ Correct answer:**

> **Write configuration, run terraform init, then run terraform apply.**

The working directory should be initialized before Terraform can reliably plan and apply infrastructure changes.

**Explanation**

A typical Terraform workflow starts with writing configuration, then running terraform init to prepare the working directory, followed by plan and apply to review and create infrastructure. Some workflows include validate and plan explicitly, but init must happen before the first real apply.

[↑ Back to top](#contents)

---

## Question 12

`Backends`

Which backend is used when Terraform CLI has no explicit backend configuration?

**✅ Correct answer:**

> **Local**

The local backend is Terraform's default.

**Explanation**

Terraform uses the local backend by default and stores state in the working directory.

[↑ Back to top](#contents)

---

## Question 13

`State Management`

A team runs a refresh-only operation. Which task is not the main purpose of that mode?

**✅ Correct answer:**

> **Apply new desired configuration changes**

Refresh-only is not intended to create, change, or delete resources.

**Explanation**

Refresh-only mode reconciles state with real infrastructure without applying normal desired configuration changes.

[↑ Back to top](#contents)

---

## Question 14

`State Management`

What is a key benefit of Terraform state?

**✅ Correct answer:**

> **It tracks managed infrastructure for future plans.**

State maps Terraform configuration to real infrastructure.

**Explanation**

Terraform state lets Terraform understand what it manages and what must change during future operations.

[↑ Back to top](#contents)

---

## Question 15

`Variables & Outputs`

A variable must follow a company naming rule, and Terraform should stop when the input is invalid.

What should you add?

**✅ Correct answer:**

> **A variable validation block**

Variable validation can enforce custom input rules and return useful error messages.

**Explanation**

Input variable validation is used when invalid input should block planning or applying with a clear error message.

[↑ Back to top](#contents)

---

## Question 16

`CLI Commands`

Before creating an execution plan, a developer wants to check whether the Terraform configuration is syntactically valid and internally consistent.

Which command should be used?

**✅ Correct answer:**

> **terraform validate**

terraform validate checks the configuration syntax and internal consistency without creating infrastructure.

**Explanation**

terraform validate is commonly used before planning or applying changes. It helps catch syntax and configuration errors early, but it does not contact providers in the same way as plan or apply.

[↑ Back to top](#contents)

---

## Question 17

`State Management`

A DevOps team uses a shared remote backend for Terraform. Several engineers may run plan and apply during the same day.

Which capability prevents concurrent operations from writing to the same state file at the same time?

**✅ Correct answer:**

> **State locking**

State locking ensures that only one Terraform operation can modify the state at a time.

**Explanation**

Terraform state locking protects the state file from concurrent modification. This is especially important in team environments where multiple users or pipelines may operate against the same backend.

[↑ Back to top](#contents)

---

## Question 18

`Providers`

A resource block is shown below:

```hcl
resource "azurerm_resource_group" "main" {
  name     = "test-rg"
  location = "West Europe"
}
```

What is the provider for this resource?

**✅ Correct answer:**

> **azurerm**

**Explanation**

Terraform resource blocks use the following syntax:

```hcl
resource "<PROVIDER>_<RESOURCE_TYPE>" "<RESOURCE_NAME>" {
  ...
}
```

For this resource:

```hcl
resource "azurerm_resource_group" "main"
Provider = azurerm
Resource Type = resource_group
Resource Name = main
Resource Group Name Value = test-rg
```

Since the resource type begins with **azurerm_**, Terraform uses the **AzureRM provider**.  
Key Concept

Terraform resource type format:

```hcl
<PROVIDER>_<RESOURCE_TYPE>
```

Examples:

```hcl
azurerm_resource_group
azurerm_virtual_network
azurerm_linux_virtual_machine
```

All of these use the **azurerm** provider.

[↑ Back to top](#contents)

---

## Question 19

`State Management`

Which values are generally excluded from Terraform state? (Choose two.)

**✅ Correct answers:**

> **Ephemeral resource data**

Ephemeral data is not intended to persist in state.

> **Write-only arguments**

Write-only arguments are not stored like normal readable attributes.

**Explanation**

Terraform state stores data needed for future operations, but ephemeral values and write-only arguments are generally not persisted like normal attributes.

[↑ Back to top](#contents)

---

## Question 20

`CLI Commands`

A configuration passes terraform validate, but terraform plan fails with a cloud provider authentication error.

Why did validate not detect the problem?

**✅ Correct answer:**

> **terraform validate only performs local configuration checks.**

terraform validate checks syntax and internal consistency but does not perform the same provider API operations as plan.

**Explanation**

terraform validate is a static validation command. It can confirm that configuration is syntactically valid and internally consistent, but provider authentication and permission problems usually appear during plan or apply.

[↑ Back to top](#contents)

---

## Question 21

`Variables & Outputs`

A variable block is shown below:

```hcl
variable "tags" {
  description = "Data tags for resources"

  type = __________
}
```

You plan to use this variable as the value of the tags argument in multiple resources.

The variable must store a collection of **key-value pairs**, where each value is a string.

Which type constraint should you use?

**✅ Correct answer:**

> **type = map(string)**

A Terraform **map** stores data as key-value pairs.

Example:

```hcl
tags = {
  Environment = "Production"
  Owner       = "DevOps"
  Project     = "Terraform"
}
```

Since each key maps to a string value, the correct type constraint is:

```hcl
type = map(string)
```

**Explanation**

Terraform collection types:

```hcl
map(string)   # key-value pairs
list(string)  # ordered list
set(string)   # unordered unique values
object({...}) # fixed schema
```

For resource tags, Terraform providers commonly use:

```hcl
map(string)
```

[↑ Back to top](#contents)

---

## Question 22

`CLI Commands`

After reviewing a Terraform plan, an engineer approves the deployment.

Which two things are changed by terraform apply? (Choose two.)

**✅ Correct answers:**

> **The real infrastructure managed by providers**

terraform apply calls provider APIs to create, update, or delete real resources.

> **The Terraform state**

terraform apply updates state so it reflects the latest managed infrastructure.

**Explanation**

terraform apply executes the proposed changes and updates both the remote or local state and the actual infrastructure. It does not edit source files or version-control history.

[↑ Back to top](#contents)

---

## Question 23

`State Management`

A platform engineer renamed a Terraform resource block from aws_s3_bucket.images_old to aws_s3_bucket.images. The existing S3 bucket must remain in place and must not be recreated.

Which Terraform feature should be used to preserve the state mapping?

**✅ Correct answer:**

> **Add a moved block**

A moved block tells Terraform that the resource address changed and allows the existing state object to be tracked under the new address.

**Explanation**

A moved block is the supported Terraform mechanism for refactoring resource addresses without destroying and recreating infrastructure. It updates Terraform's state mapping from the old address to the new address during planning and apply.

[↑ Back to top](#contents)

---

## Question 24

`Security & Best Practices`

A team needs to provide API tokens to Terraform runs without writing them into Terraform files.

Which locations are appropriate? (Choose three.)

**✅ Correct answers:**

> **An external secrets manager**

A secrets manager provides controlled access to credentials.

> **Sensitive workspace variables**

Sensitive workspace variables can hide values from normal display.

> **Sensitive environment variables**

Sensitive environment variables can supply credentials at runtime.

**Explanation**

Secrets should be kept out of Terraform configuration and version control. Managed variables and secret-management systems reduce exposure risk.

[↑ Back to top](#contents)

---

## Question 25

`Providers`

A platform team wants Terraform runs to remain predictable across developer laptops and CI/CD runners.

Why should provider versions be constrained in the configuration?

**✅ Correct answer:**

> **To avoid unexpected behavior from uncontrolled provider upgrades.**

Constraining provider versions helps ensure that all users and pipelines install compatible provider versions.

**Explanation**

Provider version constraints improve reproducibility by limiting which provider versions Terraform may install. This reduces the risk that a provider upgrade changes behavior unexpectedly across environments.

[↑ Back to top](#contents)

---

## Question 26

`Terraform Basics`

**You have a saved execution plan that contains the desired changes for infrastructure managed by Terraform.**

**You run the following command:**

```hcl
terraform apply my.tfplan
```

**Terraform returns the following error:**

```hcl
Error: Saved plan is stale

The given plan file can no longer be applied because the state
was changed by another operation after the plan was created.
```

**How can you successfully apply the desired changes?**

**✅ Correct answers:**

> **Generate a new execution plan using terraform plan, then apply the new plan.**

Running:

```hcl
terraform plan -out=new.tfplan
```

creates a new execution plan using the latest state information.

You can then apply it:

```hcl
terraform apply new.tfplan
```

This is the recommended solution.

> **Run terraform apply without the saved execution plan file.**

Running:

```hcl
terraform apply
```

without a saved plan causes Terraform to generate a fresh execution plan automatically before applying changes.

Because the new plan is based on the current state, the stale plan problem is resolved.

**Explanation**

Saved plans are tied to a specific version of the Terraform state.

If the state changes after a plan is created:

```hcl
Old State  → Plan Created
State Changes
Plan Becomes Stale
```

Terraform requires a **new plan** before changes can be applied.

[↑ Back to top](#contents)

---

## Question 27

`CLI Commands`

What does terraform destroy do in the current Terraform context?

**✅ Correct answer:**

> **It destroys infrastructure objects tracked in the current state**

terraform destroy plans and removes managed infrastructure from the current state context.

**Explanation**

terraform destroy is a convenience command for removing all managed infrastructure in the current state context after confirmation or auto approval.

[↑ Back to top](#contents)

---

## Question 28

`Modules`

A child module has an output that should be visible after running Terraform from the root module.

What should you add?

**✅ Correct answer:**

> **A root output referencing the child module output**

Root outputs are displayed and can reference child module outputs.

**Explanation**

To display a child module output, expose it through an output block in the root module.

[↑ Back to top](#contents)

---

## Question 29

`Terraform Resource Management`

A team wants Terraform to recreate one problematic resource during the next apply while leaving the rest of the infrastructure unchanged.

Which option is appropriate?

**✅ Correct answer:**

> **terraform apply -replace=resource_address**

The replace option marks a specific resource instance for replacement.

**Explanation**

The replace option is used when a specific managed resource should be destroyed and recreated during apply.

[↑ Back to top](#contents)

---

## Question 30

`State Management`

A database already exists and must be imported into Terraform.

Which two items are required for the import mapping? (Choose two.)

**✅ Correct answers:**

> **The provider-specific resource ID**

The provider-specific ID identifies the real object.

> **The target Terraform resource address**

The target address tells Terraform where to record the object in state.

**Explanation**

Importing existing infrastructure requires both the external object ID and the Terraform address that will manage it.

[↑ Back to top](#contents)

---

## Question 31

`CLI Commands`

Is terraform destroy the only way Terraform can remove infrastructure?

**✅ Correct answer:**

> **No, terraform apply can delete resources removed from configuration.**

When a managed resource is removed from configuration, apply can plan its deletion.

**Explanation**

terraform destroy is not the only deletion path. Normal apply can also delete resources when they are no longer declared.

[↑ Back to top](#contents)

---

## Question 32

`Security & Best Practices`

A security team is reviewing how Terraform state is handled.

Which practice best reduces the risk of exposing secrets that may appear in the state file?

**✅ Correct answer:**

> **Use a secured remote backend with strict access control.**

A secured remote backend can restrict access and may provide encryption and audit controls depending on the backend.

**Explanation**

Terraform state can include sensitive values such as passwords, tokens, and resource attributes. Treating state as sensitive means using secure storage, encryption where available, least-privilege access, and avoiding commits to version control.

[↑ Back to top](#contents)

---

## Question 33

`HCP Terraform`

A networking workspace produces outputs that a compute workspace needs.

Which HCP Terraform features can automate this dependency? (Choose two.)

**✅ Correct answers:**

> **Remote state sharing**

Remote state sharing lets another workspace consume approved outputs.

> **Run triggers**

Run triggers can start a dependent workspace after an upstream run finishes.

**Explanation**

HCP Terraform can connect related workspaces through shared outputs and run triggers, which is useful for layered infrastructure.

[↑ Back to top](#contents)

---

## Question 34

`CLI Commands`

A count value was corrected after too many virtual machines were declared.

What must be done to make real infrastructure match the updated configuration?

**✅ Correct answer:**

> **Run terraform apply and review the planned changes**

terraform apply reconciles real infrastructure with the corrected desired configuration.

**Explanation**

After changing a resource argument such as count, run plan or apply to let Terraform adjust real infrastructure to match configuration.

[↑ Back to top](#contents)

---

## Question 35

`Terraform Configuration`

Which statements about Terraform custom conditions are correct? (Choose two.)

**✅ Correct answers:**

> **Postconditions can check results after evaluation.**

Postconditions validate results after Terraform evaluates an object.

> **Preconditions can check requirements before evaluation.**

Preconditions validate assumptions before Terraform evaluates an object.

**Explanation**

Custom conditions help teams express assumptions directly in Terraform configuration before or after evaluation.

[↑ Back to top](#contents)

---

## Question 36

`HCP Terraform`

Which HCP Terraform capabilities are not part of the local Terraform CLI workflow alone? (Choose three.)

**✅ Correct answers:**

> **Remote runs**

Remote runs execute Terraform operations in HCP Terraform.

> **Private module registry**

A private registry helps organizations share internal modules.

> **Team-based access controls**

Team-based access controls manage permissions across users and teams.

**Explanation**

HCP Terraform adds collaboration, governance, private registry, access control, and remote execution features on top of Terraform core.

[↑ Back to top](#contents)

---

## Question 37

`Terraform Expressions and Functions`

Your Terraform configuration retrieves information about an existing Azure Storage Account.

```hcl
data "azurerm_storage_account" "logs" {
  name                = var.storage_account_name
  resource_group_name = var.resource_group_name
}

resource "azurerm_storage_container" "archive" {
  name = ____________________
}
```

The Storage Container name should be created using:

- The Storage Account name
- Followed by a hyphen (-)
- Followed by the word archive

For example, if the Storage Account name is:

```hcl
prodstorage
```

the container name should become:

```hcl
prodstorage-archive
```

Which expression correctly fulfills this requirement?

**✅ Correct answer:**

> **"${data.azurerm_storage_account.logs.name}-archive"**

```hcl
"${data.azurerm_storage_account.logs.name}-archive"
```

This expression:

- Correctly references the data source.
- Retrieves the Storage Account name.
- Appends the suffix -archive.

If the Storage Account name is:

```hcl
prodstorage
```

the result becomes:

```hcl
prodstorage-archive
```

**Explanation**

Terraform data sources use the following syntax:

```hcl
data.<TYPE>.<NAME>.<ATTRIBUTE>
```

Example:

```hcl
data.azurerm_storage_account.logs.name
```

returns:

```hcl
prodstorage
```

String interpolation allows dynamic values to be created:

```hcl
"${data.azurerm_storage_account.logs.name}-archive"
```

Result:

```hcl
prodstorage-archive
```

This pattern is frequently used when generating resource names from existing infrastructure.

Key Concept

Data Source Reference:

```hcl
data.azurerm_storage_account.logs.name
```

String Interpolation:

```hcl
"${value}-suffix"
```

Combined Example:

```hcl
"${data.azurerm_storage_account.logs.name}-archive"
```

[↑ Back to top](#contents)

---

## Question 38

`CLI Commands`

Which statements about terraform apply are correct? (Choose two.)

**✅ Correct answers:**

> **It works against resources in the current configuration and selected workspace.**

terraform apply operates in the context of the current working directory and workspace.

> **Some provider changes may require destroying and recreating a resource.**

Some resource arguments are immutable, so providers may require replacement.

**Explanation**

terraform apply operates on the current configuration and state context. Depending on the provider and the changed arguments, Terraform may update resources in place or replace them by destroying and recreating them.

[↑ Back to top](#contents)

---

## Question 39

`Backends`

Which Terraform settings can define remote state behavior? (Choose two.)

**✅ Correct answers:**

> **A cloud block for HCP Terraform workflows**

The cloud block configures HCP Terraform integration.

> **A backend block inside the terraform block**

A backend block defines where Terraform stores state.

**Explanation**

Remote state behavior is configured through backend settings or HCP Terraform cloud settings, depending on the workflow.

[↑ Back to top](#contents)

---

## Question 40

`State Management`

Which statements describe Terraform state? (Choose two.)

**✅ Correct answers:**

> **It stores metadata needed for future planning and changes.**

Terraform uses state metadata to compare current infrastructure with desired configuration.

> **It maps Terraform resource addresses to real infrastructure objects.**

State records how Terraform-managed addresses correspond to real infrastructure.

**Explanation**

Terraform state is a core part of Terraform's workflow. It records the relationship between configuration and real infrastructure so Terraform can plan safe incremental changes.

[↑ Back to top](#contents)

---

## Question 41

`Backends`

A team already applied resources using the local backend and now wants a remote backend.

Which statement is most accurate?

**✅ Correct answer:**

> **It is possible but requires careful initialization and state migration.**

Backend migration is possible, but state must be migrated carefully.

**Explanation**

Changing backends after resources exist is possible, but it should be handled carefully with terraform init and state migration.

[↑ Back to top](#contents)

---

## Question 42

`Security & Best Practices`

Why should Terraform state be treated as sensitive?

**✅ Correct answer:**

> **It can contain secrets and detailed resource attributes.**

State may contain passwords, keys, IDs, and other sensitive attributes.

**Explanation**

Terraform state can contain sensitive values and should be protected with access control and secure storage.

[↑ Back to top](#contents)

---

## Question 43

`State Management`

A senior administrator manually deleted several instances that Terraform still declares.

What will Terraform normally do during the next apply?

**✅ Correct answer:**

> **Recreate only the missing declared resources**

Terraform will try to converge real infrastructure back to the declared configuration.

**Explanation**

When real infrastructure is missing but still declared in configuration, Terraform plans to recreate the missing managed objects.

[↑ Back to top](#contents)

---

## Question 44

`CLI Commands`

A CI/CD pipeline must save a Terraform execution plan as a file so a later approval stage can apply exactly that plan.

Which option should be used with terraform plan?

**✅ Correct answer:**

> **terraform plan -out=tfplan**

The out option writes the generated execution plan to a file that can later be passed to terraform apply.

**Explanation**

The -out option stores the generated plan as a file. This is commonly used in automation where one pipeline stage creates a plan and another stage applies the exact reviewed plan.

[↑ Back to top](#contents)

---

## Question 45

`HCP Terraform`

An HCP Terraform workspace should be reviewed for operational issues and improvement recommendations.

Which platform capability supports this need?

**✅ Correct answer:**

> **Health assessments**

Health assessments help identify workspace issues and improvement opportunities.

**Explanation**

HCP Terraform includes managed platform features for assessing workspace health and operational reliability. 

[↑ Back to top](#contents)

---

## Question 46

`Workspaces`

A company uses the same Terraform configuration for development, test, and production, but each environment needs its own separate state.

Which Terraform feature can support this requirement?

**✅ Correct answer:**

> **Workspaces**

Workspaces allow multiple state instances to be associated with the same configuration.

**Explanation**

Terraform workspaces allow a single configuration to be associated with multiple distinct state instances. They can be useful for simple environment separation, although many production teams also use separate directories or separate backend configurations.

[↑ Back to top](#contents)

---

## Question 47

`CLI Commands`

A saved plan is rejected because the state changed after the plan was created.

Which actions solve this? (Choose two.)

**✅ Correct answers:**

> **Generate a new plan and apply it**

A new plan reflects the latest state.

> **Run terraform apply without the stale saved plan**

Running apply without the stale plan creates a fresh plan from current state.

**Explanation**

A saved plan is tied to the state snapshot used when it was generated. If state changes, create a fresh plan.

[↑ Back to top](#contents)

---

## Question 48

`Security & Best Practices`

A Terraform variable is marked sensitive. What should you assume?

**✅ Correct answer:**

> **The value may still be stored in state but hidden from normal output.**

The sensitive flag mainly changes display behavior.

**Explanation**

Sensitive values are hidden from normal display, but state security is still required because values may persist in state.

[↑ Back to top](#contents)

---

## Question 49

`Variables & Outputs`

An output value is marked sensitive. What happens?

**✅ Correct answer:**

> **It is hidden from normal display but may still exist in state.**

Sensitive outputs are masked in normal CLI output but may still be stored.

**Explanation**

Sensitive output values are protected from normal display, but the state file still requires protection.

[↑ Back to top](#contents)

---

## Question 50

`Backends`

Which benefits commonly come from using a remote backend? (Choose two.)

**✅ Correct answers:**

> **State locking for safer collaboration**

Many remote backends support state locking.

> **Encryption at rest depending on backend settings**

Cloud storage backends can often provide encryption at rest.

**Explanation**

Remote backends centralize state and can provide collaboration and security features depending on backend support.

[↑ Back to top](#contents)

---

## Question 51

`State Management`

A teammate manually changes a cloud resource after you generated a local execution plan.

What should you assume about your previously generated plan?

**✅ Correct answer:**

> **It may now be stale because the real infrastructure changed.**

Manual changes can create drift, so a new plan may be required to reflect the current infrastructure.

**Explanation**

Terraform plans are generated from a snapshot of configuration, state, and provider information. If infrastructure changes outside Terraform after plan creation, the saved plan may no longer represent the current environment.

[↑ Back to top](#contents)

---

## Question 52

`State Management`

Your organization created a database manually in a cloud provider. You now want Terraform to manage that existing database without deleting and recreating it.

What is the role of an import block?

**✅ Correct answer:**

> **It associates an existing real-world object with a Terraform resource address.**

An import block maps an existing infrastructure object to a resource address in Terraform state.

**Explanation**

Import blocks allow Terraform to adopt infrastructure that already exists outside Terraform. The resource still needs a corresponding configuration block, and the import block provides the external resource ID and target Terraform address.

[↑ Back to top](#contents)

---

## Question 53

`State Management`

A resource was manually deleted outside Terraform.

What is the safest normal workflow to let Terraform reconcile the environment?

**✅ Correct answer:**

> **Run terraform plan and terraform apply the required corrective changes**

Planning and applying lets Terraform detect drift and reconcile infrastructure.

**Explanation**

Terraform should normally detect drift during planning and reconcile the environment through apply rather than manual state edits.

[↑ Back to top](#contents)

---

## Question 54

`CLI Commands`

Which command should be used to preview destructive actions before removing all managed infrastructure?

**✅ Correct answer:**

> **terraform plan -destroy**

terraform plan -destroy creates a destroy plan for review.

**Explanation**

terraform plan -destroy lets a team review what would be destroyed before actually running a destroy operation.

[↑ Back to top](#contents)

---

## Question 55

`CLI Commands`

A saved Terraform plan file was generated by one engineer. Another engineer has access to the same working directory and backend permissions.

Which statement is correct?

**✅ Correct answer:**

> **Any authorized user or pipeline can apply the saved plan file.**

Terraform relies on permissions, backend access, and provider credentials available to whoever runs apply.

**Explanation**

Terraform does not bind a saved plan to the individual who created it. The user or automation applying the plan must still have the required backend and provider permissions.

[↑ Back to top](#contents)

---

## Question 56

`Terraform Resource Management`

Consider the following Terraform resource:

```hcl
resource "aws_instance" "dev" {
  count = 2

  tags = {
    Name = "terraform-${count.index}"
  }
}
```

Terraform will create two EC2 instances:

```hcl
terraform-0
terraform-1
```

How would you reference the **Name** value of the second instance?

**✅ Correct answer:**

> **aws_instance.dev[1].tags.Name**

When a resource uses the count meta-argument, Terraform creates multiple instances and assigns them **zero-based indexes**.

For this resource:

```hcl
aws_instance.dev[0]
aws_instance.dev[1]
```

The second instance has index:

```hcl
1
```

To access its Name tag:

```hcl
aws_instance.dev[1].tags.Name
```

**Explanation**

Resources created with count are indexed starting at **0**:

```hcl
count = 2
```

creates:

```hcl
aws_instance.dev[0]
aws_instance.dev[1]
```

To access an attribute:

```hcl
aws_instance.dev[INDEX].ATTRIBUTE
```

Example:

```hcl
aws_instance.dev[1].tags.Name
```

[↑ Back to top](#contents)

---

## Question 57

`State Management`

A virtual machine resource is removed from Terraform configuration but still exists in state.

What happens on the next apply?

**✅ Correct answer:**

> **Terraform plans to destroy the VM**

If a resource is no longer declared, Terraform plans to remove the real object to match configuration.

**Explanation**

Terraform compares configuration with state. If a tracked resource is removed from configuration, apply normally plans to destroy it.

[↑ Back to top](#contents)

---
