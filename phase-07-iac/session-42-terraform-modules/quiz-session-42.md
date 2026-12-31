# Quiz — Session 42: Modules and Environments

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What turns a folder into a Terraform module?

- **A.** A `module.json` file
- **B.** Publishing it to the Terraform Registry
- **C.** Nothing special: any folder of `.tf` files can be called with a `module` block and a `source`
- **D.** A `provider` block inside it

### Q2 · Apply

The network module has an output `public_subnet_ids`. The web-server module has an input `subnet_ids`. What do you write in the root?

- **A.** `subnet_ids = module.network.public_subnet_ids`
- **B.** `subnet_ids = output.network.public_subnet_ids`
- **C.** `subnet_ids = var.public_subnet_ids`
- **D.** `subnet_ids = data.network.public_subnet_ids`

### Q3 · Analyse

Servers are created with `count = length(var.teams)` and `teams = ["asha", "meera", "ravi"]`. Asha leaves; you remove `"asha"`. What
does the plan do?

- **A.** Destroys only Asha's server
- **B.** Changes or replaces the servers at positions 0 and 1 (Meera's and Ravi's move up) and destroys position 2
- **C.** Nothing: Terraform tracks servers by name
- **D.** Fails with an error

### Q4 · Recall

What does this block do?

```hcl
moved {
  from = aws_instance.team[1]
  to   = aws_instance.team["meera"]
}
```

- **A.** Moves the server to another subnet
- **B.** Copies the server, then deletes the old one
- **C.** Renames the server's `Name` tag
- **D.** Tells Terraform the existing object at `[1]` is now at `["meera"]`, so it updates the state instead of recreating

### Q5 · Apply

dev and prod use the same modules. How do you make sure a change to dev can never touch prod's resources?

- **A.** Use one folder and remember which `.tfvars` you passed
- **B.** Give prod's servers different names
- **C.** Separate root folders, each with its own backend key (and values), so each has its own state
- **D.** Run prod's plans only on Fridays

### Q6 · Analyse

In `envs/prod`, the first `plan` wants to **destroy** dev's server and create prod's. What's the most likely cause?

- **A.** prod's `.tfvars` has the wrong CIDR
- **B.** prod's backend `key` was copied from dev, so prod is reading dev's state
- **C.** The AWS provider version differs
- **D.** The servers are in the same AZ

### Q7 · Recall

You create the workspace `feature-x` in a configuration whose backend key is `ws-demo/terraform.tfstate`. Where is its state?

- **A.** In `.terraform/` on your laptop
- **B.** In the same object as the default workspace
- **C.** In a new bucket
- **D.** Under `env:/feature-x/ws-demo/terraform.tfstate` in the same bucket

### Q8 · Apply

When are workspaces a good fit?

- **A.** For short-lived copies of the same configuration, such as testing a branch, with the same backend and credentials
- **B.** For separating dev and prod
- **C.** For separating AWS accounts
- **D.** Never: they're deprecated

### Q9 · Recall

What does a `dynamic "ingress"` block do in the web-server module's security group?

- **A.** Opens all ports dynamically
- **B.** Creates a separate security group per port
- **C.** Generates one `ingress` block per item of a collection (`web_ports`)
- **D.** Refreshes the rules on every plan

### Q10 · Analyse

The web-server module reads the AMI from the SSM parameter and sets `ignore_changes = [ami]`. Why both?

- **A.** New servers get the current Ubuntu image, but a newer image doesn't replace running servers on the next plan
- **B.** SSM parameters are cheaper than AMI IDs
- **C.** `ignore_changes` makes the instance boot faster
- **D.** Without it, Terraform can't read SSM parameters
