# Secure Cloud Infrastructure with Terraform

Production-grade secure AWS environment deployed 
entirely with Terraform Infrastructure as Code. 
Built and destroyed with a single command.

## Architecture
Internet
|
Internet Gateway
|
VPC (10.0.0.0/16)
|
├── Public Subnet (10.0.1.0/24)
│       └── EC2 Instance (hardened)
│
└── Private Subnet (10.0.2.0/24)
└── (future: RDS, internal services)
EC2 → IAM Role → S3 Bucket (no keys needed)

## What Gets Deployed

| Resource | Configuration |
|----------|--------------|
| VPC | Custom 10.0.0.0/16, DNS enabled |
| Public Subnet | 10.0.1.0/24, ap-southeast-1a |
| Private Subnet | 10.0.2.0/24, ap-southeast-1b |
| Internet Gateway | Attached to VPC |
| Security Group | SSH restricted to specific IP only |
| IAM Role | Least privilege, S3 read only |
| EC2 Instance | t3.micro, encrypted disk, hardened |
| S3 Bucket | Encrypted, versioned, HTTPS only |

## Security Controls Implemented

### Network Security
- Custom VPC isolates all resources
- Security group allows SSH from ONE IP only
- No dangerous ports open to internet
- Public and private subnet separation

### Identity and Access
- EC2 uses IAM Role — zero hardcoded credentials
- IAM policy scoped to specific S3 bucket only
- SSM enabled for keyless server access
- Root login disabled on EC2

### Data Security
- S3 encrypted at rest with AES-256
- S3 versioning enabled
- All S3 public access blocked at 4 levels
- S3 HTTPS-only enforced via bucket policy
- EC2 root volume encrypted

### Infrastructure as Code Security
- All resources tagged for tracking
- Checkov IaC scanner integrated
- No secrets or credentials in code
- Everything reproducible and auditable

## Tech Stack

Terraform · AWS VPC · EC2 · S3 · IAM · 
KMS · CloudTrail · GuardDuty · GitHub Actions

## Usage

### Prerequisites
```bash
terraform --version  # >= 1.0
aws configure        # configure credentials
```

### Deploy
```bash
terraform init
terraform plan -var="my_ip=YOUR_IP/32"
terraform apply -var="my_ip=YOUR_IP/32"
```

### Outputs After Deploy
ec2_instance_id   = "i-070e55105e891c7cb"
ec2_public_ip     = "54.254.183.119"
s3_bucket_name    = "secure-aws-67876b13"
security_group_id = "sg-01fb970f65b350a2f"
vpc_id            = "vpc-0bfa40049c9e54b7f"

### Destroy
```bash
terraform destroy -var="my_ip=YOUR_IP/32"
```

Complete infrastructure removed in under 60 seconds.

## Security Checks Passed

| Check | Tool | Result |
|-------|------|--------|
| Public S3 bucket | Manual + Scanner | PASS |
| IAM least privilege | Manual review | PASS |
| Encrypted storage | AWS Console | PASS |
| SSH restricted | Security group | PASS |
| No hardcoded keys | Code review | PASS |
| HTTPS only S3 | Bucket policy | PASS |

## Project Structure
terraform-secure-aws/
├── main.tf        # Provider configuration
├── variables.tf   # Input variables
├── vpc.tf         # Network infrastructure
├── security.tf    # Security groups
├── iam.tf         # IAM roles and policies
├── s3.tf          # Secure S3 bucket
├── ec2.tf         # Hardened EC2 instance
└── outputs.tf     # Output values

## Author

Musab Elfurgi | Cloud Engineering Student
Asia Pacific University (APU) Malaysia
GitHub: github.com/Mus06-ap