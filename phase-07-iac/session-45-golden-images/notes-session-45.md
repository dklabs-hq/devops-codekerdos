# Session Notes — Session 45: Golden Images

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 7 · Infrastructure as Code | 45 of 47 (5 of 7 in Phase 7) | [0709](0709-golden-image-packer.md) · [0710](0710-image-pipeline.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Instead of installing software on every server at boot, **Packer** bakes your Ansible roles into a tested, encrypted, versioned
**golden AMI**; a pipeline builds it from reviewed code with an OIDC role, **publishes** the released image ID in Parameter Store, and
Terraform rolls servers out by **replacing** them when that ID changes.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | Quiz 44 recap; frying vs baking |
| 0:05–0:20 | 0709 Steps 0–1: Packer installed and verified; the template block by block; what never goes into an image |
| 0:20–0:35 | 0709 Steps 2–3: `packer build` (10 minutes: watch the temporary instance and security group meanwhile); inspect the AMI |
| 0:35–0:50 | 0709 Step 4 and Fix-it: the module takes `ami_id`; launch from the image in seconds; the duplicate AMI name |
| 0:50–1:00 | 0710 Steps 0–2: the build-only `ob-packer` role; the `golden-image` environment; the first release by hand |
| 1:00–1:35 | 0710 Steps 3–4: Terraform reads the parameter; the workflow; a release through a PR (approve the build, ~10 minutes) |
| 1:35–1:50 | 0710 Step 5: "No changes?" `ignore_changes`, then `replace_triggered_by` + `create_before_destroy`: the rollout |
| 1:50–2:00 | 0710 Fix-it (the decoded `UnauthorizedOperation`); both `verify.sh`; **cleanup** (images, snapshots, disable the schedule) |

> 💡 Start the PR build of 0710 Step 4 before the break: its 10 minutes of building happen while you read the workflow.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Baking images (0709)

| Concept | What it means | Remember |
|---|---|---|
| **Golden image** | An AMI with everything generic already installed and configured | Bake the slow, shared parts; write only per-server identity at boot |
| **Packer template** | `packer { required_plugins }`, `variable`, `source "amazon-ebs"`, `build { provisioner … post-processor … }` | `packer init` · `fmt` · `validate` · `build` |
| **`source_ami_filter`** | The base image, found by name pattern **and owner ID** | Canonical is `099720109477`: never trust a name alone |
| **Secure build instance** | `temporary_security_group_source_public_ip`, IMDSv2, encrypted volume | As locked down as a server; Packer deletes it afterwards |
| **`ansible-local`** | Runs your roles **on** the build instance | No second SSH connection, no host-key shortcut |
| **Generalise** | Remove build tools and caches; `cloud-init clean --machine-id` | Every server gets its own identity and SSH host keys |
| **No secrets in images** | Anyone who can launch it can read them, in every copy | Secrets at deploy time (lab 0711) |
| **Tags, `deprecate_at`, unique names** | `Role`, `Golden`, `ImageVersion`, `GitCommit`; expiry; `ob-web-<version>-<time>` | Find images by tags or a published ID, never by name |

![Golden image with Packer](images/0709-golden-image.svg)

### Releasing and rolling out images (0710)

| Concept | What it means | Remember |
|---|---|---|
| **Image pipeline** | validate on PRs; build on `main`/schedule after approval; publish; prune | Images are releases: reviewed, approved, traceable to a commit |
| **Build-only OIDC role** | Trust `…:environment:golden-image`; Packer's EC2 actions in one Region; `PutParameter` on one path | Least privilege proved by running the job, not by guessing |
| **Release pointer** | SSM parameter `/orbit/golden-ami/web`, `--data-type aws:ec2:image` | Terraform deploys the published ID; rollback = write the old ID back |
| **Immutable infrastructure** | Servers are replaced, never patched in place | A new image = new servers |
| **`ignore_changes = [ami]`** | Changes to the attribute never cause an update | Right for Canonical's weekly AMIs; wrong for your releases |
| **`replace_triggered_by`** | Replace this resource when another one changes | `terraform_data.image` changes when `ami_id` does |
| **`create_before_destroy`** | The new server exists (and passed its postcondition) before the old one goes | With a load balancer: no downtime (Auto Scaling instance refresh) |
| **Retention** | Keep the newest N images; deregister the rest **with their snapshots** | Snapshots are what cost money |

![Image pipeline](images/0710-image-pipeline.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

The full list is in the [Terraform and Ansible cheat sheet](../session-41-terraform-fundamentals/cheatsheet-terraform-ansible.md).

| Command | What it does |
|---|---|
| `packer init .` · `packer fmt -check -diff .` · `packer validate -var owner=… .` | Download pinned plugins · format check · validate |
| `packer build -var owner=… .` | Build the image (writes `manifest.json`) |
| `aws ec2 describe-images --owners self --filters Name=tag:Golden,Values=true` | Your golden images |
| `aws ssm put-parameter --name /orbit/golden-ami/web --type String --data-type aws:ec2:image --value ami-… --overwrite` | Release an image |
| `aws ssm get-parameter-history --name /orbit/golden-ami/web` | Every release, by whom |
| `aws ec2 deregister-image --image-id ami-… --delete-associated-snapshots` | Remove an image and its snapshots |
| `aws sts decode-authorization-message --encoded-message …` | Read an encoded EC2 `UnauthorizedOperation` |
| `gh workflow disable packer.yml` | Stop the monthly build when you're done |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| A secret in the image (token, key, `.env`) | Every copy, and everyone who can launch it, has it forever | Inject at deploy time; check `golden.yml` for empty secrets |
| `source_ami_filter` without `owners` | "ubuntu" from a stranger's account may be picked | `owners = ["099720109477"]` |
| A fixed `ami_name` | The second build fails; `force_deregister` would delete your rollback | Timestamp in the name; find by tags or ID |
| Terraform "most recent image" in production | An untested build goes live on the next apply | Deploy the published ID (SSM parameter) |
| No `cloud-init clean` | Every server shares the build's machine ID and state | Generalise in the last provisioner |
| Forgetting retention and the schedule | Snapshots and monthly builds cost money for ever | Prune in the pipeline; `gh workflow disable` after the lab |
| Removing "unneeded" actions from a pipeline role by guessing | The next run fails with an encoded `UnauthorizedOperation` | Decode it, then trim by evidence |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Base images (OS + hardening, owned by security) and app images built on top; EC2 Image Builder or HCP Packer as managed options.
- Images are tested before release (launch, smoke test, InSpec/Goss, a CVE scan) and promoted dev → prod through separate parameters.
- Auto Scaling groups read the image from SSM (`resolve:ssm:`) and roll out with an instance refresh behind a load balancer.
- Monthly (or weekly) rebuilds keep the fleet patched; deprecated images can't be launched by accident.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Review a Packer Template

```bash
cd ~/codekerdos/labs/ob-infra/packer && cat web.pkr.hcl golden.yml > /tmp/packer-review.txt
```

```text
Review this Packer template and Ansible playbook for building an AWS AMI. List concrete security and reliability problems only
(base image trust, network exposure of the build instance, IMDS, encryption, secrets baked into the image, image identity and
generalisation, naming, plugin pinning). For each: the line, the risk, the fix. Don't suggest disabling SSH host key checking.
```

**Prove it:** for every finding, point at the line in the file and at the lab step that covers it; reject findings that don't match
the file. The template has no secrets, IPs or account IDs, so it's safe to share; never paste `manifest.json` with your account's AMI
IDs next to your account ID, or any part of `tf-env.sh`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What's a golden image? When would you bake, and when would you configure at boot?
2. What must never go into an image, and why?
3. How do you make sure an image starts from a trusted base image?
4. Your pipeline builds a new AMI. How does it reach the servers, and how do you roll back?
5. What do `ignore_changes`, `replace_triggered_by` and `create_before_destroy` each do? Give a case for each.
6. A pipeline fails with an encoded `UnauthorizedOperation`. What do you do?
7. How do you stop old images and snapshots from piling up?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Packer](https://developer.hashicorp.com/packer/docs) · [Amazon plugin](https://developer.hashicorp.com/packer/integrations/hashicorp/amazon) · [Ansible plugin](https://developer.hashicorp.com/packer/integrations/hashicorp/ansible) · [`hashicorp/setup-packer`](https://github.com/hashicorp/setup-packer)
- [Terraform `lifecycle`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) · [`terraform_data`](https://developer.hashicorp.com/terraform/language/resources/terraform-data) · [AMI lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ami-deprecate.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 46 — **Secrets and Role Tests**: secrets from AWS Secrets Manager and Parameter Store (created by Terraform
without being stored, read by Ansible and by the servers themselves), then Molecule tests for your roles, in CI.
