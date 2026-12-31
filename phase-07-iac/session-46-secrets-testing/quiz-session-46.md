# Quiz — Session 46: Secrets and Role Tests

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Terraform must create a database password and store it in Secrets Manager. Which combination keeps the password out of the state?

- **A.** `resource "random_password"` and `secret_string`
- **B.** `sensitive = true` on the output
- **C.** An encrypted S3 state bucket
- **D.** `ephemeral "random_password"` and the write-only `secret_string_wo` with `secret_string_wo_version`

### Q2 · Apply

The shop banner text must be configurable per environment. Where does it belong?

- **A.** A Secrets Manager secret
- **B.** A plain `String` parameter in Parameter Store (or a variable in Git)
- **C.** The golden image
- **D.** Ansible Vault

### Q3 · Analyse

The server's policy has `Resource: arn:aws:secretsmanager:ap-south-1:<account>:secret:orbit/dev/shop-db`, and reading the secret gives `AccessDeniedException`. Why?

- **A.** Secret ARNs end with a hyphen and 6 random characters, so this ARN matches nothing
- **B.** The secret is in another Region
- **C.** Servers can never read Secrets Manager; only Lambda can
- **D.** The instance needs a restart to pick up policies

### Q4 · Recall

After a rotation, the secret has two versions labelled `AWSCURRENT` and `AWSPREVIOUS`. What do they mean?

- **A.** The production and the test value
- **B.** Encrypted and plain-text copies
- **C.** The value apps should use now, and the one before it (for a safe switch-over)
- **D.** Two Regions

### Q5 · Analyse

You rotated with `terraform apply -var db_password_version=2`. A teammate later runs a plain `terraform apply`. What happens?

- **A.** Nothing: Terraform remembers the last `-var`
- **B.** The version goes back to 1, so Terraform writes a **new** password again, unplanned
- **C.** The apply fails
- **D.** The old password comes back

### Q6 · Apply

`lookup('amazon.aws.secretsmanager_secret', 'orbit/dev/shop-db')` in a playbook: where does it run, with which credentials?

- **A.** On each server, with the server's IAM role
- **B.** In AWS Lambda
- **C.** On GitHub's servers
- **D.** On the control node (your laptop or the CI runner), with its AWS session

### Q7 · Recall

What does Molecule's `idempotence` stage do?

- **A.** It checks the YAML syntax
- **B.** It runs the role on two containers at once
- **C.** It applies the role a second time and fails if any task reports `changed`
- **D.** It deletes the container

### Q8 · Apply

You add a check for the new security headers to `verify.yml` **before** changing the role, and run `molecule verify`. What should you see, and why do it this way?

- **A.** The check fails: it proves the test can detect the missing headers; then you change the role until it passes
- **B.** The check passes, because Molecule fixes the role
- **C.** Molecule refuses to run tests for features that don't exist
- **D.** The container is rebuilt automatically

### Q9 · Analyse

A role ends with `ansible.builtin.command: nginx -s reload`, and Molecule's idempotence stage fails. What's the right fix?

- **A.** Remove the idempotence stage from `test_sequence`
- **B.** Add `ignore_errors: true`
- **C.** Run Molecule with `-v`
- **D.** Remove the task: the `notify` handlers already reload nginx (after `nginx -t`) when the configuration changes

### Q10 · Recall

Why does the scenario's `prepare.yml` install `python3`, `sudo` and `iproute2`?

- **A.** They make the container faster
- **B.** A cloud image has them, the minimal container image doesn't; without them Ansible can't run, `become` fails, or facts differ between runs
- **C.** Molecule's Docker driver requires them on your laptop
- **D.** The role uninstalls them

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
