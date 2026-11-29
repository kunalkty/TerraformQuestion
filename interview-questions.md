# Terraform Interview Q&A

**1. What is Infrastructure as Code and why use it?**
Infrastructure defined in version-controlled files instead of manual steps. You get repeatability, review through pull requests, fewer manual errors, faster provisioning and documentation by default.

**2. How does Terraform differ from Ansible or CloudFormation?**
Terraform is declarative and cloud-agnostic, with a provider ecosystem and state. Ansible is mainly configuration management and procedural. CloudFormation is AWS-only.

**3. Explain init, plan and apply.**
`init` sets up providers, modules and the backend. `plan` computes the diff between config, state and reality. `apply` executes it and updates state.

**4. What is state and why does it matter?**
It maps config to real resource IDs and stores attributes. Without it Terraform cannot tell what it already manages. It may contain secrets, so store it remotely, encrypted, with locking.

**5. How do you handle drift?**
Run `plan` to detect it. Either apply to revert the change or use `apply -refresh-only` to accept it. Then fix the process that allowed manual changes.

**6. count versus for_each?**
`count` uses numeric indexes and is fragile when list items are removed. `for_each` uses stable keys from a map or set, so unrelated resources are untouched.

**7. How do you rename a resource without recreating it?**
Use a `moved` block, or `terraform state mv` for a one-off command.

**8. How do you adopt an existing resource?**
Write the resource block, then use an `import` block or `terraform import`. Run `plan` until it shows no changes.

**9. How do you manage secrets?**
Keep them out of code and Git. Use environment variables, Vault or a cloud secrets manager, and sensitive variables in HCP Terraform. Remember they still appear in state.

**10. How do you structure environments?**
Separate directories or workspaces per environment, remote state per environment, and reusable modules. For strong isolation use separate accounts and credentials, not only CLI workspaces.

**11. What are modules and how do you version them?**
Reusable groups of resources with inputs and outputs. Pin registry modules with `version`, and Git modules with `?ref=` tags.

**12. How would you run Terraform in CI/CD?**
Run `fmt -check`, `validate` and `plan -out` on pull requests. Require approval, then `apply` the saved plan on merge. Use remote state with locking and short-lived credentials.

**13. Two people run apply at once. What happens?**
State locking blocks the second run on backends that support it. If a lock is stuck after a crash, use `terraform force-unlock`.

**14. What does `lifecycle` do?**
It customizes resource behavior: `prevent_destroy` blocks deletion, `create_before_destroy` swaps replacement order, and `ignore_changes` skips listed attributes during planning.

**15. How do you debug a failing run?**
Set `TF_LOG=DEBUG` with `TF_LOG_PATH`, run `validate`, test expressions in `terraform console`, and inspect state with `state show`.
