# Terraform Remote State, State Locking and VPC Peering

**Region:** `ap-southeast-1` (Singapore)

## Scenario

Your team is moving Terraform state off laptops. State must live in a shared S3 bucket, and DynamoDB must lock it so two engineers cannot apply at the same time.

You will then use that remote backend to build two isolated VPCs, connect them with VPC peering, and prove that instances in each VPC can reach each other over private IPs.

## Architecture

<img width="1360" height="1000" alt="image" src="https://github.com/user-attachments/assets/305ce47a-3472-4cde-ae13-c5c501258ee8" />


*Backend bootstrap and main network stack in the same AWS account and region.*

## Requirements

### Part 1: Backend bootstrap

Create a separate Terraform configuration in `backend/`. It uses **local state**. It must create the following resources:

| Resource | Requirement |
| --- | --- |
| S3 bucket | Globally unique name. Versioning enabled. Server-side encryption (`AES256`). All four public-access-block settings on. |
| DynamoDB table | Hash key `LockID` (type `S`). On-demand billing (`PAY_PER_REQUEST`). |

Output the bucket name and the table name.

### Part 2: Move to the remote backend

In `main/`, configure `backend "s3"` with `bucket`, `key`, `region`, `dynamodb_table` and `encrypt = true`.

Use the following key:

```text
iac/vpc-peering/terraform.tfstate
```

Run `terraform init` and confirm the state object exists in S3. If no state has yet been written, check again after the first successful apply or state migration.

### Part 3: Two VPCs

| Configuration | VPC-A | VPC-B |
| --- | --- | --- |
| CIDR | `10.0.0.0/16` | `10.1.0.0/16` |
| Subnet | `10.0.1.0/24` | `10.1.1.0/24` |
| Internet access | Internet gateway + default route | Internet gateway + default route |

- CIDRs must not overlap.
- Put the VPC code in a reusable module (`modules/vpc`) and call it twice.
- Use variables for every CIDR, the region, the instance type and your IP. Hardcoded values are not accepted.
- Tag every resource with `Project`, `Env` and `ManagedBy = terraform`.

### Part 4: VPC peering

- Create a peering connection between VPC-A and VPC-B. Both are in the same account and region, so auto-accept it.
- Add a route in **each** VPC route table that sends the other VPC's CIDR to the peering connection.
- The peering status must be `active`.

### Part 5: Instances and security groups

Launch one Amazon Linux 2023 instance in each VPC.

- Use a **free-tier-eligible** instance type. The lab default is `t3.micro`; verify eligibility for your account before applying.
- Set the type through `var.instance_type`. Do not hardcode it.
- Keep the root volume at the AMI default size (8 GiB, gp3).
- Use the SSM public parameter to find the AMI. Do not hardcode an AMI ID.

| Security group | Inbound rules |
| --- | --- |
| SG-A | SSH (22) from `my_ip/32`. ICMP from `10.1.0.0/16`. |
| SG-B | SSH (22) from `my_ip/32`. ICMP from `10.0.0.0/16`. |

Output the public and private IPs of both instances.

### Part 6: Prove state locking works

1. Open two terminals in `main/`.
2. In terminal 1, start `terraform apply` and **do not answer the prompt**.
3. In terminal 2, run `terraform plan`.
4. Terminal 2 must fail with `Error acquiring the state lock`. Save the error output.
5. While terminal 1 still waits, run:

   ```bash
   aws dynamodb scan --table-name <table> --region ap-southeast-1
   ```

   Save the output. It must show the lock item with its `ID`.

6. Cancel terminal 1 (answer `no`).
7. Simulate a stuck lock: start an apply, kill the process with `Ctrl+C` twice, then release the lock if a stale lock remains:

   ```bash
   terraform force-unlock <LOCK_ID>
   ```

   Never force-unlock an active operation.

### Part 7: Verify connectivity on both sides

Connect to each instance over SSH and test the **private** IP of the other one.

**From EC2-A:**

```bash
ping -c 4 <EC2-B private IP>
```

**From EC2-B:**

```bash
ping -c 4 <EC2-A private IP>
```

Both must show **0% packet loss**.

Then prove that the peering is what makes this work: remove one peering route, run `terraform apply`, and show that the ping fails. Restore the route and show that it works again.

## Constraints

- Do not commit `*.tfstate`, `.terraform/` or key files.
- Do not open SSH to `0.0.0.0/0`.
- Do not use hardcoded credentials in any `.tf` file.
- EC2 instances must use a free-tier-eligible type. `var.instance_type` must have a `validation` block that rejects any other type.
- Run `terraform fmt` and `terraform validate` before you submit.

## Submission checklist

Put these in an `evidence/` folder:

- [ ] `backend/` and `main/` Terraform code with `modules/vpc`
- [ ] Screenshot or CLI output of the S3 state object, with versioning enabled
- [ ] Output of `aws dynamodb describe-table` showing the `LockID` key
- [ ] The `Error acquiring the state lock` message
- [ ] The DynamoDB scan output that shows the lock item
- [ ] `aws ec2 describe-vpc-peering-connections` output with status `active`
- [ ] Route table output for both VPCs
- [ ] `aws ec2 describe-instances` output showing the instance type of both instances
- [ ] Ping output from EC2-A to EC2-B and from EC2-B to EC2-A
- [ ] Ping failure after the route is removed, and success after it is restored

## Grading

| Area | Points |
| --- | ---: |
| Backend bucket and table are correct (versioning, encryption, public block, `LockID`) | 20 |
| Main stack uses the remote backend and migrates cleanly | 15 |
| Two VPCs, built from a module, with variables and tags | 15 |
| Peering is active and routes exist in both directions | 20 |
| Lock test is shown and `force-unlock` is used correctly | 15 |
| Two-way ping, plus the route-removal test | 15 |
| **Total** | **100** |

## Hints

- The backend block cannot use variables. Pass values with `-backend-config` or write them in directly.
- `aws_vpc_peering_connection` with `auto_accept = true` works when both VPCs are in the same account and region.
- Find the AMI with `data "aws_ssm_parameter"` and the following path:

  ```text
  /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64
  ```

- Check which instance types are free tier in your account before you apply:

  ```bash
  aws ec2 describe-instance-types --region ap-southeast-1 \
    --filters Name=free-tier-eligible,Values=true \
    --query "InstanceTypes[*].InstanceType" --output text
  ```

- A validation block for the instance type can look like this:

  ```hcl
  variable "instance_type" {
    type    = string
    default = "t3.micro"

    validation {
      condition     = contains(["t3.micro", "t2.micro"], var.instance_type)
      error_message = "Use a free-tier-eligible instance type (t3.micro recommended)."
    }
  }
  ```

  Adjust the example allowlist to the eligible instance types available to your account and compatible with the x86_64 AMI.

- Get your public IP with `curl ifconfig.me`.
- A lock that stays after a crash shows up as a row in the DynamoDB table. `force-unlock` removes it.
