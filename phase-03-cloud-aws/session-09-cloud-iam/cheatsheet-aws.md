# 🧰 AWS CLI Cheat Sheet — Phase 3

> One page for the terminal next to you. Region `ap-south-1` unless noted. 🔐 = never paste the output into chats or AI tools.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔑 Sign In and Look Around

| Command | Does |
|---|---|
| `aws configure set region ap-south-1` · `aws configure get region` | Default Region |
| `aws login --remote` · `aws logout` | Short-lived CLI credentials from your console sign-in (CLI ≥ 2.32) |
| `aws sts get-caller-identity` | Who am I? |
| `aws freetier get-account-plan-state --region us-east-1` | Plan, credits left, expiry |
| `export AWS_PAGER=""` | No pager for long outputs |

**Output tricks:** `--query 'Items[].Name'` (JMESPath) · `--output text|table|json` · filters: `--filters Name=tag:Name,Values=ob-web`
· raw strings in queries: `"Items[?Name=='x']"` · numbers/booleans: `` `5` ``, `` `false` ``

## 👤 IAM

| Command | Does |
|---|---|
| `aws iam create-group` · `attach-group-policy` · `add-user-to-group` | Group-based permissions |
| `aws iam create-policy --policy-document file://p.json` · `create-policy-version --set-as-default` | Managed policies |
| `aws iam simulate-principal-policy --policy-source-arn … --action-names … --resource-arns …` | Prove access |
| `aws iam create-role --assume-role-policy-document file://trust.json` · `attach-role-policy` · `put-role-policy` | Roles |
| `aws iam create-instance-profile` · `add-role-to-instance-profile` | Roles for EC2 |
| `aws sts assume-role --role-arn … --role-session-name <person>` 🔐 | Temporary credentials |

**Evaluation:** default deny → explicit **Deny** wins → otherwise an **Allow** is needed. Bucket actions on `arn:aws:s3:::b`, object
actions on `arn:aws:s3:::b/*`.

## 🖥️ EC2 and Systems Manager

| Command | Does |
|---|---|
| `aws ec2 run-instances --image-id resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id --instance-type t3.micro …` | Launch Ubuntu 24.04 |
| `--user-data file://u.sh --metadata-options HttpTokens=required --iam-instance-profile Name=…` | First-boot script, IMDSv2, role |
| `aws ec2 wait instance-running` · `describe-instances --query 'Reservations[0].Instances[0].PublicIpAddress'` | Wait · IP |
| `aws ec2 stop-instances` · `start-instances` · `terminate-instances` | Lifecycle |
| `aws ec2 authorize-security-group-ingress --group-id … --protocol tcp --port 80 --cidr 0.0.0.0/0` | Open a port |
| `… --source-group <sg>` · `revoke-security-group-ingress` | SG-to-SG rule · remove a rule |
| `aws ssm send-command --document-name AWS-RunShellScript --parameters '{"commands":["…"]}'` | Run a command, no SSH |
| `aws ec2 get-console-output --instance-id … --latest` | Boot log |

## 🪣 S3

| Command | Does |
|---|---|
| `aws s3api create-bucket --bucket b --create-bucket-configuration LocationConstraint=ap-south-1` | Bucket |
| `aws s3 cp` · `sync [--delete --dryrun]` · `ls --recursive` · `rm` · `rb --force` | Files |
| `aws s3api put-bucket-versioning --versioning-configuration Status=Enabled` · `list-object-versions` | Versioning |
| `aws s3api copy-object --copy-source "b/k?versionId=…"` | Restore a version |
| `aws s3api put-bucket-lifecycle-configuration --lifecycle-configuration file://l.json` | Lifecycle |
| `aws s3 website s3://b/ --index-document index.html` · `put-bucket-policy` | Static site |
| `aws s3 presign s3://b/k --expires-in 300` 🔐 | Temporary link |

## 🌐 VPC

See the [VPC & CIDR cheat sheet](../session-12-vpc/cheatsheet-vpc-cidr.md). Public subnet = route `0.0.0.0/0 → igw`.

## 🗄️ RDS

| Command | Does |
|---|---|
| `aws rds create-db-subnet-group` · `create-db-instance … --manage-master-user-password --no-publicly-accessible --storage-encrypted` | Private DB |
| `aws rds wait db-instance-available` · `describe-db-instances --query 'DBInstances[0].Endpoint.Address'` | Wait · endpoint |
| `aws rds create-db-snapshot` · `restore-db-instance-to-point-in-time --restore-time … --vpc-security-group-ids …` | Backups |
| `aws rds modify-db-instance --no-deletion-protection --apply-immediately` · `delete-db-instance --skip-final-snapshot` | Delete |

## 📈 CloudWatch, SNS, CloudTrail

| Command | Does |
|---|---|
| `aws cloudwatch list-metrics --namespace …` · `put-metric-alarm` · `set-alarm-state` | Metrics and alarms |
| `aws sns create-topic` · `subscribe --protocol email` · `publish` | Notifications |
| `aws logs tail <group> --since 15m` · `put-retention-policy` · `test-metric-filter` · `put-metric-filter` | Logs |
| `aws logs start-query` · `get-query-results` | Logs Insights |
| `aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=…` | Who did what (IAM events: `--region us-east-1`) |

## 💾 Backup and 💰 Cost

| Command | Does |
|---|---|
| `aws backup create-backup-vault` · `create-backup-plan` · `create-backup-selection` · `start-backup-job` | AWS Backup |
| `aws ce get-cost-and-usage --group-by Type=DIMENSION,Key=SERVICE` (US$0.01 per call) | Spend by service |
| `aws budgets describe-budgets --account-id …` | Budgets |
| `aws ec2 describe-volumes --filters Name=status,Values=available` · `describe-addresses` | Waste hunting |

## ⚡ Lambda, API Gateway, AI

| Command | Does |
|---|---|
| `aws lambda create-function --runtime python3.13 --handler app.lambda_handler --zip-file fileb://f.zip --role …` | Function |
| `aws lambda invoke --cli-binary-format raw-in-base64-out --payload '{…}' out.json` | Call it |
| `aws lambda update-function-code` · `update-function-configuration` · `wait function-updated-v2` | Deploy |
| `aws apigatewayv2 create-api --protocol-type HTTP` · `create-integration` · `create-route` · `create-stage --auto-deploy` | HTTP API |
| `aws lambda add-permission --principal apigateway.amazonaws.com --source-arn …` | Let the API invoke |
| `aws comprehend detect-sentiment` · `rekognition detect-labels` · `polly synthesize-speech` | AI services |
| `aws bedrock-runtime converse --region us-east-1 --model-id amazon.nova-micro-v1:0 --messages '…'` | Foundation model |

## 🧹 End of Every Lab

`verify.sh` → **Cleanup block** → `waste-finder.sh` (lab 0314) says `CLEAN` → `aws logout` at the end of the day.
