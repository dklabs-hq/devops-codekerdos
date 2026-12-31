# Quiz — Session 41: Terraform Fundamentals

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What does `.terraform.lock.hcl` record, and what do you do with it?

- **A.** Your AWS credentials, so you keep it out of Git
- **B.** The exact provider versions and their checksums, so you commit it and every machine installs the same build
- **C.** Who holds the state lock right now
- **D.** A copy of the state, as a backup

### Q2 · Apply

You change the `bucket` argument of `aws_s3_bucket.assets` to a new name. The plan shows `-/+` and `# forces replacement` on the
`bucket` line. What happens if you apply?

- **A.** S3 renames the bucket and keeps its objects
- **B.** Nothing: Terraform ignores name changes
- **C.** Terraform creates a second bucket and keeps both
- **D.** Terraform destroys the old bucket (with its objects, if it's allowed to) and creates a new one

### Q3 · Analyse

Ravi renamed `aws_s3_bucket.assets` to `aws_s3_bucket.product_images` in the code. Nothing else changed. The plan says
`1 to add, 1 to destroy`. What's the right fix?

- **A.** A `moved` block from `aws_s3_bucket.assets` to `aws_s3_bucket.product_images`
- **B.** Apply, then upload the objects again
- **C.** Delete the state file and run `terraform import`
- **D.** Rename it back and never rename resources

### Q4 · Recall

`tf-env.sh` exports `TF_VAR_admin_cidr`. What does Terraform do with it?

- **A.** Nothing: Terraform only reads `.tfvars` files
- **B.** It uses it as the provider's Region
- **C.** It fills the variable `admin_cidr`
- **D.** It writes it into the state bucket's policy

### Q5 · Apply

Meera and you run `terraform apply` on the same configuration at the same moment. The backend is S3 with `use_lockfile = true`. What
happens?

- **A.** Both applies run and the last one wins
- **B.** The second one fails with `Error acquiring the state lock` and changes nothing
- **C.** Terraform merges both plans
- **D.** The state bucket's versioning keeps both results

### Q6 · Recall

A bucket was made by hand in the console. How do you bring it under Terraform **without** recreating it?

- **A.** Write a matching `resource` block and apply
- **B.** Delete it and let Terraform create it
- **C.** An `import` block (and `plan -generate-config-out` to write its code), then review and apply
- **D.** `terraform state rm`

### Q7 · Analyse

Someone added a tag to the exports bucket in the console. You run `terraform apply -refresh-only` and confirm. What changed?

- **A.** The state now records the new tag; nothing in AWS changed
- **B.** The tag was removed from the bucket
- **C.** The code now contains the tag
- **D.** The bucket was replaced

### Q8 · Apply

`plan` fails with `Error acquiring the state lock`. The lock info shows `Who: you@laptop`, created 40 minutes ago, from an apply you
killed with Ctrl+C. Nobody else works on this configuration. What do you do?

- **A.** Delete the state file in the bucket
- **B.** Wait: locks expire after an hour
- **C.** Run `apply -lock=false` from now on
- **D.** Make sure no Terraform process is running, then `terraform force-unlock` with the lock's ID

### Q9 · Recall

Why is the state bucket private, encrypted and versioned, with `prevent_destroy`?

- **A.** S3 requires it for any bucket over 1 MB
- **B.** State can contain sensitive values and is the only map of what Terraform owns: protect it, and keep old versions to restore a broken state
- **C.** So GitHub can read it
- **D.** To make `terraform plan` faster

### Q10 · Analyse

Why does `tf-env.sh` turn your SSO sign-in into environment variables instead of using an IAM user's access keys?

- **A.** Terraform can't use access keys
- **B.** Environment variables are encrypted
- **C.** The credentials are temporary and expire, so there's no long-lived key to leak in a file, a screenshot or an AI chat
- **D.** Access keys don't work in ap-south-1
