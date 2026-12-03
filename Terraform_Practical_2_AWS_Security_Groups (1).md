# Terraform Practical 2: AWS Security Groups with EC2

## Beginner-friendly, step-by-step hands-on lab

**Previous lesson:** Creating an AWS EC2 instance using Terraform  
**Current lesson:** Creating an AWS Security Group and attaching it to an EC2 instance  
**Platform:** AWS  
**Tool:** Terraform  
**Estimated duration:** 90–120 minutes

---

## 1. Learning objectives

By the end of this practical, students will be able to:

- Explain what an AWS Security Group does.
- Differentiate inbound and outbound rules.
- Identify common ports such as SSH (22) and HTTP (80).
- Create a Security Group using Terraform.
- Restrict SSH access to a trusted IP address.
- Allow HTTP traffic to a web server.
- Attach a Security Group to an EC2 instance.
- Update firewall rules and observe Terraform's proposed changes.
- Verify the configuration in AWS.
- Clean up lab resources safely.

## 2. What is an AWS Security Group?

An AWS Security Group acts as a virtual firewall for supported AWS resources, such as EC2 instances.

It controls which network traffic is allowed to reach an instance and which traffic is allowed to leave it.

A Security Group contains:

- **Inbound rules:** Control incoming traffic.
- **Outbound rules:** Control outgoing traffic.

Example:

```text
                   Internet
                      |
             +------------------+
             |  Security Group  |
             |                  |
             | Inbound rules:   |
             | SSH - 22         |
             | HTTP - 80        |
             +------------------+
                      |
                      v
                EC2 Instance
                 Ubuntu Linux
```

### Important ports

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | SSH remote login |
| 80 | TCP | HTTP website |
| 443 | TCP | HTTPS website |
| 3306 | TCP | MySQL database |
| 8080 | TCP | Common application port |

For this lab, we will use ports 22 and 80.

## 3. Understand inbound and outbound rules

### Inbound rule

An inbound rule controls traffic coming into an EC2 instance.

Example:

```text
Internet
   |
   | TCP port 22
   v
Security Group
   |
   v
EC2 Instance
```

This allows SSH connections when the source IP matches the rule.

### Outbound rule

An outbound rule controls traffic leaving an EC2 instance.

Example:

```text
EC2 Instance
   |
   | Allowed outbound traffic
   v
Internet
```

For this beginner lab, we will allow outbound traffic to all destinations. In production, outbound access should be restricted to the destinations and ports the application actually needs.

## 4. Practical scenario

Imagine that you have created an EC2 instance using Terraform.

Now you want to:

1. Connect to the instance using SSH.
2. Host a website on the instance.
3. Access the website through a browser.

You need firewall rules for these requirements.

| Requirement | Port | Source |
|---|---:|---|
| SSH access | 22 | Your public IP only |
| Website access | 80 | Anywhere (`0.0.0.0/0`) |
| Outbound traffic | All | Anywhere (`0.0.0.0/0`) |

**Security warning:** Never expose SSH port 22 to `0.0.0.0/0` for this exercise. Use your own public IP with `/32`. Do not use a private LAN address such as `192.168.x.x` as the source.

## 5. Prerequisites

Students should have:

- An AWS account.
- Terraform installed.
- AWS CLI installed (recommended for checking the active identity).
- AWS credentials configured securely.
- Basic knowledge of EC2 and Terraform.
- The EC2 Terraform project from the previous lesson.

Check Terraform:

```bash
terraform version
```

Check AWS CLI:

```bash
aws --version
```

Check which AWS identity is active:

```bash
aws sts get-caller-identity
```

If the identity command fails, configure credentials before continuing. Prefer an IAM role, AWS IAM Identity Center, or another approved credential method. Do not hard-code access keys in Terraform files or commit credentials to GitHub.

## 6. Continue with the previous Terraform project

Use the same Terraform project directory and the same Terraform state that you used in the EC2 creation lesson.

Example:

```text
terraform-ec2-project/
|
|-- main.tf
|-- variables.tf
|-- outputs.tf
|-- terraform.tfstate
```

**Important:** Do not create a second, unrelated Terraform project for this exercise if you want to modify the EC2 instance created in the previous lesson. Terraform must use the state that already manages that instance.

Before making changes, inspect the current state:

```bash
terraform state list
```

You should see the EC2 resource address, for example:

```text
aws_instance.devops_server
```

Your resource address may be different. Use the exact address shown by your state.

## 7. Step 1 — Find your public IP address

We will allow SSH only from the student's public IP address.

On the student's computer, open a browser and search for:

```text
What is my public IP address?
```

Copy the public IPv4 address.

Example:

```text
203.0.113.25
```

The example address above is reserved for documentation and is not a real student IP.

We will add `/32` to the address:

```text
203.0.113.25/32
```

Explain:

- `/32` means one IPv4 address.
- It does not allow every IP address.
- Each student should enter their own public IP.

If the student's public IP changes, SSH access may stop working until the variable is updated.

## 8. Step 2 — Create a variable for the SSH source IP

Open `variables.tf`.

Add:

```hcl
variable "ssh_allowed_cidr" {
  description = "Public IPv4 CIDR allowed to connect through SSH"
  type        = string

  validation {
    condition     = can(cidrnetmask(var.ssh_allowed_cidr))
    error_message = "Enter a valid IPv4 CIDR, such as your-public-ip/32."
  }
}
```

This variable makes the allowed SSH source configurable instead of hard-coding it inside the Security Group.

Create a file named `terraform.tfvars` in the same directory:

```hcl
ssh_allowed_cidr = "YOUR_PUBLIC_IP/32"
```

Replace `YOUR_PUBLIC_IP` with the actual public IP address.

Example only:

```hcl
ssh_allowed_cidr = "203.0.113.25/32"
```

Do not commit `terraform.tfvars` to a public GitHub repository.

## 9. Step 3 — Find the default VPC

A Security Group must belong to a VPC.

For this beginner exercise, we will look up the account's default VPC in the selected AWS region.

Add this block to `main.tf`:

```hcl
data "aws_vpc" "default" {
  default = true
}
```

Explain the difference:

- `resource` creates or manages an object.
- `data` reads information about an existing object.

We are not creating a VPC here. We are looking up the existing default VPC.

If the selected region does not have a default VPC, this lookup will fail. In that case, use an existing VPC ID as an input variable instead.

## 10. Step 4 — Create the Security Group

Add the following resource to `main.tf`:

```hcl
resource "aws_security_group" "web_sg" {
  name        = "terraform-web-sg"
  description = "Allow SSH from my IP and HTTP web traffic"
  vpc_id      = data.aws_vpc.default.id

  tags = {
    Name        = "terraform-web-sg"
    Environment = "Training"
  }
}
```

Explain each line:

| Code | Meaning |
|---|---|
| `resource` | Declares an infrastructure resource |
| `aws_security_group` | AWS Security Group resource type |
| `web_sg` | Terraform's local resource name |
| `name` | Name displayed in AWS |
| `description` | Purpose of the Security Group |
| `vpc_id` | VPC where the Security Group belongs |
| `tags` | Metadata for identifying the resource |

At this stage, the Security Group resource exists in the Terraform configuration, but we have not added its traffic rules yet.

## 11. Step 5 — Add the SSH inbound rule

Add this separate rule resource to `main.tf`:

```hcl
resource "aws_vpc_security_group_ingress_rule" "allow_ssh" {
  security_group_id = aws_security_group.web_sg.id

  description = "SSH from the student's public IP"
  cidr_ipv4   = var.ssh_allowed_cidr
  from_port   = 22
  to_port     = 22
  ip_protocol = "tcp"
}
```

Explain:

- `security_group_id`: Identifies the Security Group receiving the rule.
- `cidr_ipv4`: Defines the permitted source IPv4 CIDR.
- `from_port`: First port in the allowed range.
- `to_port`: Last port in the allowed range.
- `ip_protocol`: Network protocol.

Since both port values are 22, only TCP port 22 is allowed by this rule.

## 12. Step 6 — Add the HTTP inbound rule

Add:

```hcl
resource "aws_vpc_security_group_ingress_rule" "allow_http" {
  security_group_id = aws_security_group.web_sg.id

  description = "HTTP web traffic"
  cidr_ipv4   = "0.0.0.0/0"
  from_port   = 80
  to_port     = 80
  ip_protocol = "tcp"
}
```

Explain:

- Port 80 is used for HTTP.
- `0.0.0.0/0` means any IPv4 source.
- This is appropriate for a public demonstration website, not for private administrative services.

## 13. Step 7 — Add the outbound rule

Add:

```hcl
resource "aws_vpc_security_group_egress_rule" "allow_all_outbound" {
  security_group_id = aws_security_group.web_sg.id

  description = "Allow outbound IPv4 traffic"
  cidr_ipv4   = "0.0.0.0/0"
  ip_protocol = "-1"
}
```

Explain:

- This rule allows all outbound IPv4 protocols and ports.
- It is intentionally broad for this beginner lab.
- Production systems should use the least access necessary.

## 14. Step 8 — Attach the Security Group to the existing EC2 instance

Find the EC2 resource in `main.tf`.

It may look similar to:

```hcl
resource "aws_instance" "devops_server" {
  ami           = "YOUR_VALID_AMI_ID"
  instance_type = var.instance_type

  tags = {
    Name = "terraform-devops-server"
  }
}
```

Add this argument inside the existing EC2 resource:

```hcl
vpc_security_group_ids = [
  aws_security_group.web_sg.id
]
```

The EC2 resource should now look like:

```hcl
resource "aws_instance" "devops_server" {
  ami           = "YOUR_VALID_AMI_ID"
  instance_type = var.instance_type

  vpc_security_group_ids = [
    aws_security_group.web_sg.id
  ]

  tags = {
    Name = "terraform-devops-server"
  }
}
```

**Important:** Keep the actual AMI ID, instance type, key name, subnet settings, and other settings from your previous working project. Do not replace them with the example placeholders above.

If your EC2 instance uses a non-default VPC, make sure the Security Group and instance are in the same VPC.

## 15. Step 9 — Review the complete project structure

Your project should now look similar to:

```text
terraform-ec2-project/
|
|-- main.tf
|-- variables.tf
|-- outputs.tf
|-- terraform.tfvars
|-- .gitignore
|-- .terraform/
|-- terraform.tfstate
```

The `.terraform` directory and state file are created or maintained by Terraform. Do not edit the state file manually.

Add these entries to `.gitignore`:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
crash.log
```

Keep a secure backup of important state files. For team or production work, use a properly configured remote backend with state locking where supported.

## 16. Step 10 — Format the Terraform code

Run:

```bash
terraform fmt
```

This formats the Terraform files.

## 17. Step 11 — Initialize Terraform

Run:

```bash
terraform init
```

Terraform initializes the working directory and installs the required providers.

If this is the same project as the previous lesson, Terraform may report that the directory is already initialized. That is normal; review any backend or provider messages carefully.

## 18. Step 12 — Validate the configuration

Run:

```bash
terraform validate
```

Expected result:

```text
Success! The configuration is valid.
```

If you see an error, read the filename and line number. Check braces, quotes, resource names, and variable names.

## 19. Step 13 — Generate an execution plan

Run:

```bash
terraform plan
```

Review the plan before applying it.

Because we are adding a Security Group and rules and attaching the group to an existing EC2 instance, Terraform should show the Security Group and rule resources to be created and an update to the EC2 instance.

The exact plan depends on the previous configuration and state.

Look for a summary similar in concept to:

```text
Plan: 4 to add, 1 to change, 0 to destroy.
```

The exact counts may differ.

**Teaching point:** `terraform plan` previews the changes. It does not apply them.

If Terraform proposes destroying and recreating the EC2 instance, stop and inspect the plan before proceeding. Do not blindly approve unexpected replacement.

## 20. Step 14 — Apply the changes

Run:

```bash
terraform apply
```

Review the plan shown by Terraform.

If the changes are correct, type:

```text
yes
```

Terraform will create the Security Group and rules, then associate the Security Group with the EC2 instance.

## 21. Step 15 — Verify the Security Group in AWS Console

1. Sign in to the AWS Console.
2. Open the EC2 service.
3. Select **Security Groups** in the navigation panel.
4. Find `terraform-web-sg`.
5. Open the Security Group.
6. Review the inbound rules.
7. Review the outbound rules.
8. Open the EC2 instance and inspect its Security tab to confirm the group is attached.

Expected inbound-rule concept:

| Type | Protocol | Port | Source |
|---|---|---:|---|
| SSH | TCP | 22 | Your public IP/32 |
| HTTP | TCP | 80 | 0.0.0.0/0 |

Expected outbound-rule concept:

| Type | Protocol | Port | Destination |
|---|---|---|---|
| All traffic | All | All | 0.0.0.0/0 |

## 22. Step 16 — Test SSH connectivity

From the student's computer, connect using the same key pair configured for the EC2 instance:

```bash
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

Replace the placeholders with the actual key file and public IP.

If the connection fails, check:

- The EC2 instance is running.
- The instance has a reachable public IP or another valid network path.
- The key pair and username are correct.
- The Security Group allows SSH from the student's current public IP.
- The subnet route table and network ACLs permit the traffic.
- The student's local network allows outbound SSH.

## 23. Step 17 — Install a simple web server

After connecting to Ubuntu EC2, run:

```bash
sudo apt update
sudo apt install -y nginx
```

Check the service:

```bash
sudo systemctl status nginx
```

If it is running, the web server is ready.

Open this URL in a browser:

```text
http://YOUR_EC2_PUBLIC_IP
```

Expected result: the default Nginx welcome page.

If the page does not load, check the EC2 Security Group's HTTP rule, the instance's public reachability, subnet routing, and Nginx status.

## 24. Step 18 — Modify a Security Group rule

Now demonstrate how Terraform manages changes.

For example, add HTTPS access on port 443.

Add this resource to `main.tf`:

```hcl
resource "aws_vpc_security_group_ingress_rule" "allow_https" {
  security_group_id = aws_security_group.web_sg.id

  description = "HTTPS web traffic"
  cidr_ipv4   = "0.0.0.0/0"
  from_port   = 443
  to_port     = 443
  ip_protocol = "tcp"
}
```

Run:

```bash
terraform fmt
terraform validate
terraform plan
```

Ask students:

**What change does Terraform want to make?**

Expected concept:

```text
1 resource to add
0 resources to change
0 resources to destroy
```

The exact plan can differ if other changes are present.

Apply the change:

```bash
terraform apply
```

Type `yes` after reviewing the plan.

Explain that Terraform updates the infrastructure to match the configuration.

Note: Adding an inbound rule permits network traffic on port 443; it does not install or configure an HTTPS server or certificate.

## 25. Step 19 — Remove the HTTPS rule

To demonstrate rule removal, delete only the `allow_https` resource block from `main.tf`.

Run:

```bash
terraform plan
```

Terraform should propose removing that rule.

Apply:

```bash
terraform apply
```

Review the plan and confirm.

The SSH and HTTP rules should remain.

## 26. Troubleshooting

### Problem 1: Invalid CIDR

Example error:

```text
Invalid CIDR notation
```

Check that the value includes the correct network suffix.

Example format:

```text
YOUR_PUBLIC_IP/32
```

### Problem 2: No default VPC

The data lookup may fail if there is no default VPC in the selected region.

Use an existing VPC ID as a variable and ensure the EC2 instance and Security Group use that same VPC.

### Problem 3: SSH connection timed out

Check:

- SSH source IP is correct.
- Port 22 is allowed.
- EC2 is running.
- Public IP and routing are correct.
- Network ACLs and local network restrictions are not blocking the connection.

### Problem 4: Website is not opening

Check:

```bash
sudo systemctl status nginx
```

Check the Security Group inbound rule for TCP port 80.

Also check public IP, route table, and network ACLs.

### Problem 5: Terraform wants to replace EC2

Do not approve automatically.

Review the plan and identify which EC2 argument is forcing replacement. Confirm that the change is intended before applying it.

## 27. Student practice tasks

Ask students to complete these tasks independently:

- [ ] Create a Security Group using Terraform.
- [ ] Add an SSH inbound rule.
- [ ] Restrict SSH to their own public IP.
- [ ] Add an HTTP inbound rule.
- [ ] Add an outbound rule.
- [ ] Attach the Security Group to the existing EC2 instance.
- [ ] Run `terraform fmt`.
- [ ] Run `terraform validate`.
- [ ] Review `terraform plan`.
- [ ] Apply the changes.
- [ ] Verify the Security Group in AWS.
- [ ] Connect to EC2 using SSH.
- [ ] Install Nginx.
- [ ] Open the web page in a browser.
- [ ] Add an HTTPS rule.
- [ ] Remove the HTTPS rule using Terraform.

## 28. Mini assignment

**Scenario:** Your company is hosting a web application on an EC2 instance.

Create a Security Group with these requirements:

| Requirement | Port | Access |
|---|---:|---|
| SSH | 22 | Only your public IP |
| HTTP | 80 | Public |
| HTTPS | 443 | Public |

Additional requirements:

1. Use Terraform variables for the SSH CIDR and AWS region.
2. Use Terraform resources for the Security Group and its rules.
3. Attach the Security Group to the EC2 instance.
4. Add meaningful tags.
5. Verify all rules in AWS.
6. Do not expose SSH to everyone.

## 29. Interview questions

**Q1. What is an AWS Security Group?**  
An AWS Security Group is a virtual firewall that controls inbound and outbound traffic for associated resources.

**Q2. What is an inbound rule?**  
An inbound rule controls traffic coming into a resource.

**Q3. What is an outbound rule?**  
An outbound rule controls traffic leaving a resource.

**Q4. Which port is used for SSH?**  
TCP port 22.

**Q5. Which port is used for HTTP?**  
TCP port 80.

**Q6. What does `0.0.0.0/0` mean?**  
It represents all IPv4 addresses.

**Q7. What does `/32` mean in an IPv4 CIDR?**  
It represents one IPv4 address.

**Q8. How do you attach a Security Group to an EC2 instance in Terraform?**  
Use the `vpc_security_group_ids` argument in the `aws_instance` resource.

**Q9. What is the difference between a Terraform resource and a data source?**  
A resource manages infrastructure; a data source reads information about existing infrastructure.

**Q10. What happens when you remove a rule from Terraform configuration and apply the change?**  
Terraform plans to remove the managed rule so the real infrastructure matches the configuration.

## 30. Important cleanup instructions

This lab modifies the EC2 instance created in the previous lesson. Do not destroy the entire project unless you intend to remove that EC2 instance too.

If this is a dedicated training project and you are ready to remove **all resources managed by its Terraform state**, run:

```bash
terraform plan -destroy
```

Review the proposed destruction carefully.

Only if the plan is correct, run:

```bash
terraform destroy
```

Type `yes` after reviewing the plan.

If you want to keep the EC2 instance, do not run `terraform destroy`. You can instead remove the lab Security Group association and the Security Group resources carefully through Terraform, after checking the plan.

Remember: AWS may charge for running resources. Check the AWS account after the lab and remove anything no longer needed.

---

## 31. Terraform commands cheat sheet

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform state list
terraform output
terraform show
terraform plan -destroy
terraform destroy
```

## 32. Teaching sequence for the instructor

| Time | Topic |
|---:|---|
| 10 min | Security Group introduction |
| 10 min | Inbound vs outbound rules |
| 10 min | Ports and CIDR |
| 15 min | Create Security Group |
| 15 min | Add SSH and HTTP rules |
| 10 min | Attach Security Group to EC2 |
| 15 min | Plan, apply and AWS verification |
| 10 min | Nginx connectivity test |
| 10 min | Student practice and questions |

## 33. What should be taught next?

After Security Groups, continue with this Terraform learning path:

1. **Security Groups** — firewall rules and EC2 attachment.
2. **Variables and tfvars** — reusable Terraform configuration.
3. **Data Sources** — retrieve existing AWS resources and AMIs.
4. **Terraform Modules** — create reusable infrastructure components.
5. **Remote State** — store state securely in an S3 backend and configure locking appropriately.
6. **Terraform Workspaces** — manage separate state instances for environments.
7. **EC2 + VPC + Subnets** — build a more complete network architecture.
8. **Terraform with GitHub and Jenkins** — automate infrastructure deployment.

**End of Terraform Practical 2.**
