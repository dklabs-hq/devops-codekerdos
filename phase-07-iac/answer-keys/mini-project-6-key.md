# Answer Key — Mini Project 6: Terraform Builds It, Ansible Configures It

> 🔒 Trainer and grader use only. The lab itself contains every command and answer (Parts A–H, the Fix-it, the stretch); this key
> is about **running** it live in a 2-hour session and **grading** it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Before class (30 minutes)

- Run the whole project yourself once, from a fresh clone of your own `ob-infra`, so you've seen the 22-resource plan, the first
  Ansible run (about 2 minutes: apt on two servers) and the rolling change.
- Check that every learner has, from earlier labs: the state bucket (0702), `modules/network` and `modules/web-server` (0703), the
  vault password file and `group_vars/role_web/vault.yml` (0708), `pin-hostkeys.sh` (0707). The start block refuses to continue
  without them and says which lab to finish.
- Ask learners to run `aws login --remote` and `source ~/codekerdos/labs/tf-env.sh` **before** the session starts: SSO sign-in in a
  room of 30 takes minutes.
- Tell learners that the project ends with **destroy** (Part H) and that the state bucket stays for the assignment.
- Lab 0713 (35 minutes) runs first in the same session: keep it to time. Part 0 of 0714 can start while 0713's verify runs.

## Running it live (≈ 75 minutes)

| Part | Time | Trainer focus |
|---|---|---|
| 0 · Start | 3 min | Green start block for everyone (the hardening role is added for learners who skipped the 0708 stretch) |
| A · Terraform | 12 min | Walk through `fileset`, `source_hash`, `content_type` and the `read_site` policy on the projector **before** the apply. Ask: "which statement is for the bucket and which for the objects?" (it pays off in Part F) |
| B · Pin, inventory, ping | 5 min | Point at `@lab_mp6`: the group comes from the `Lab` tag Terraform set. No `-i`, no IPs typed |
| C · `shop_content` + first run | 15 min | While apt runs (2 minutes), explain IMDSv2 and the instance role: where boto3 finds credentials. The boto3 warning is expected. Second run: `changed=0` |
| D · Rolling change | 10 min | Show one learner's `rollout.log` on the projector: `Monsoon Monsoon` → `Diwali Monsoon` → `Diwali Diwali`, never `DOWN` |
| E · Security proofs | 5 min | The `403` from the anonymous request and `IMDSv1: 401` are the money shots: read them out |
| F · Fix-it | 10 min | Let learners find it. Hint after 5 minutes: "what does your laptop's `aws s3 cp` prove?" |
| G · Report + verify | 10 min | Report at home is fine; `verify.sh` **must** run before Part H |
| H · Destroy | 5 min | Together on the projector; the tag search must print `0` |

- **Parking lot:** while apt runs in Part C, discuss what production would add: a load balancer with HTTPS, private subnets with a NAT
  gateway or VPC endpoints, an Auto Scaling group from an image, CloudFront for the static files.
- **If a learner's apply fails** with a quota or capacity error (`InsufficientInstanceCapacity`), they set `instance_type = "t3.small"` in
  the module call for the session and note it in the report (budget: about ₹1 an hour more).
- **If a learner's IP changed** (mobile hotspot): `source ~/codekerdos/labs/tf-env.sh` then `terraform apply` updates the SSH rule in
  place in seconds.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Grading

`verify.sh` gives the 100 core points; the pass mark is 70. The stretch line (the check block) is extra. Spot-check in the learner's
`ob-infra`:

| Look for | Good sign | Red flag |
|---|---|---|
| `envs/mp6/main.tf` | Modules called, `read_site` with `ListBucket` on the bucket and `GetObject` on `…/*` | A copy of the module code pasted in; `s3:*` or `Resource: *` |
| `envs/mp6/site/products.json` | The Diwali banner committed (Part D went through Git) | Monsoon still in Git but Diwali on the servers (uploaded by hand) |
| `ansible/roles/shop_content/` | `s3_object_info` + `s3_object get`, `overwrite: different`, no credentials | `aws_access_key` parameters, `shell: aws s3 cp` |
| `ansible/mp6.yml` | `serial` from `rolling_batch`, the post-task check | `serial` removed, `ignore_errors` |
| `incident.md` | List works, get fails, the bucket vs object ARN, fix via `git checkout` + apply | "IAM issue, fixed" |
| `mp6-report.md` | The Terraform/Ansible split in their words; four security decisions with risks; a concrete production list | Copied lab text, placeholders |
| `rollout.log` | Three phases, no `DOWN` | Missing, or `DOWN` lines unexplained |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Common problems in class

| Symptom | Cause | Fix |
|---|---|---|
| Start block: `vault.yml missing → lab 0708` | Lab 0708 Step 3 skipped | Do it now (5 minutes): `encrypt_string` the token into `group_vars/role_web/vault.yml` |
| Part A: `Error: creating S3 Bucket … BucketAlreadyOwnedByYou` | A failed earlier attempt left the bucket outside state | `terraform import aws_s3_bucket.site ob-mp6-site-<account>` (or an `import` block), then apply |
| Part B: `pin-hostkeys.sh` waits for minutes | Console output appears a few minutes after boot | It retries for 6 minutes; start Part C's file writing meanwhile |
| Part C: `Unable to locate credentials` on the servers | The instance profile isn't attached yet (servers created seconds ago) | Wait a minute and run again; check `IamInstanceProfile` with `describe-instances` |
| Part C: `vault_nginx_status_token is undefined` | The vault password line is missing from `ansible.cfg` (0708 adds it) | `grep vault_password_file ansible.cfg`; lab 0708 Step 3 |
| Part D: `rollout.log` all `DOWN` | Credentials expired inside the watcher | `source tf-env.sh`, run the watcher line again |
| Part D: only one `PLAY` batch | `-e rolling_batch=1` missing | Run again with it; the content step is idempotent |
| Part F: no error after Ravi's change | `products.json` wasn't deleted first, so `overwrite: different` didn't need to download | The lab deletes it first; run that line |
| Part H: `Destroy complete! Resources: 0 destroyed` | Ran in the wrong folder | `cd ~/codekerdos/labs/ob-infra/envs/mp6` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## After class: the cost check

Ask every learner, the same day, for a screenshot of **EC2 → Instances** (nothing running in ap-south-1) and the output of the tag
search in Part H (`0`). Two forgotten t3.micro servers with public IPs cost about ₹70 a day.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Discussion questions for the wrap-up

1. Which part of the system would you move from Ansible into Terraform, or the other way, and why? (Expected: the site files could be
   served by CloudFront from S3 directly; packages could be baked into an image; nginx config stays with Ansible.)
2. The Fix-it policy was valid IAM and passed `terraform validate`. What would have caught it before apply? (A `terraform test` with
   an assertion on the policy JSON; IAM Access Analyzer policy validation; the post-task check in a pipeline.)
3. What would change if there were 50 servers instead of 2? (`serial` as a percentage, `max_fail_percentage`, a load balancer
   draining hosts, an Auto Scaling group with a launch template.)
4. How would you run the Ansible part from GitHub Actions without SSH keys on a laptop? (OIDC for AWS, an SSH key as an environment
   secret, host keys from the console, or SSM Session Manager instead of SSH.)
