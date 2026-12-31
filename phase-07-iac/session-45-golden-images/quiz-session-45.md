# Quiz — Session 45: Golden Images

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What is a golden image?

- **A.** The first server you launched in an account, kept as a reference
- **B.** A backup snapshot taken every night from a production server
- **C.** An AMI with the generic software and configuration already installed and tested, from which servers are launched
- **D.** Canonical's official Ubuntu AMI

### Q2 · Apply

Which of these must **not** be baked into the image?

- **A.** The status-page token
- **B.** nginx and its site configuration
- **C.** The SSH hardening drop-in
- **D.** The month's security updates

### Q3 · Analyse

Why does the template's `source_ami_filter` include `owners = ["099720109477"]`?

- **A.** It makes the build faster
- **B.** It's required by Packer's syntax
- **C.** It picks the cheapest image
- **D.** Anyone can publish an AMI named like Ubuntu; the owner ID makes sure the base image comes from Canonical

### Q4 · Recall

What does `cloud-init clean --machine-id` at the end of the build achieve?

- **A.** It deletes the AMI's snapshot after registering it
- **B.** Each server launched from the image runs first-boot setup again and gets its own machine ID and SSH host keys
- **C.** It removes cloud-init from the image
- **D.** It encrypts the disk

### Q5 · Analyse

`ami_name` is set to a fixed name. The second build fails in seconds with "AMI Name … is used by an existing AMI". What's the right fix?

- **A.** Add `force_deregister = true`
- **B.** Delete the old image by hand before every build
- **C.** Build in another Region
- **D.** Put a timestamp in the name, and find images by tags or a published ID instead of by name

### Q6 · Apply

In production, which image should `terraform apply` deploy?

- **A.** The ID the pipeline published in the SSM parameter after the build passed
- **B.** Whatever image is the most recent in the account
- **C.** The AMI ID copied from the console into the code
- **D.** Canonical's newest Ubuntu image

### Q7 · Analyse

The pipeline published a new image and the parameter changed, but `terraform plan` doesn't replace the server. Why?

- **A.** The parameter is cached for 24 hours
- **B.** Terraform never replaces instances
- **C.** The instance's `lifecycle` has `ignore_changes = [ami]`
- **D.** The new AMI is still deprecated

### Q8 · Recall

What does `create_before_destroy = true` change when a server is replaced?

- **A.** Nothing: it only applies to security groups
- **B.** The new server is created (and passes its checks) before the old one is destroyed
- **C.** The old server is stopped, not terminated
- **D.** Terraform asks for confirmation twice

### Q9 · Apply

The image build in CI fails right after "Launching a source AWS instance" with `UnauthorizedOperation` and an encoded message. What do you do?

- **A.** Decode it with `aws sts decode-authorization-message`, find the denied action (here `ec2:CreateTags`), and add exactly that to the role
- **B.** Give the pipeline role `AdministratorAccess`
- **C.** Switch the workflow back to access keys
- **D.** Re-run the job until it works

### Q10 · Analyse

The lab is over. What keeps costing money unless you remove it?

- **A.** The `ob-packer` IAM role
- **B.** The GitHub environment `golden-image`
- **C.** The workflow file in the repository
- **D.** The golden images' snapshots, and the monthly scheduled build

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
