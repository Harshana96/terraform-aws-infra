# Terraform AWS Infrastructure

Provisions a complete AWS infrastructure using Terraform IaC (Infrastructure as Code).

## Infrastructure Created

| Resource | Details |
|----------|---------|
| VPC | Custom VPC with DNS support |
| Subnet | Public subnet with auto public IP |
| Internet Gateway | Connects VPC to internet |
| Route Table | Routes all traffic to internet gateway |
| Route Table Association | Links route table to subnet |
| Security Group | Allows SSH (22) and HTTP (80) |
| EC2 Instance | t2.micro Ubuntu 22.04 (free tier) |
| S3 Bucket | General purpose cloud storage |

## Architecture
```
Internet
    ↓
Internet Gateway
    ↓
VPC (10.0.0.0/16)
    ↓
Public Subnet (10.0.1.0/24)
    ↓
Security Group (port 22, 80)
    ↓
EC2 Instance (Ubuntu t2.micro)
```

## Prerequisites
- Terraform installed
- AWS CLI configured
- AWS free tier account

## Usage
```bash
# Clone the repo
git clone https://github.com/Harshana96/terraform-aws-infra
cd terraform-aws-infra

# Initialize Terraform and download providers
terraform init

# Preview what will be created
terraform plan

# Create all infrastructure on AWS
terraform apply

# Destroy everything when done (avoid charges)
terraform destroy
```

## Sample Output
```
Outputs:
ec2_public_ip  = "44.222.182.90"
s3_bucket_name = "devops-portfolio-storage-9ac5f058"
vpc_id         = "vpc-01854a318508f3c02"
```

## What I Learned
- Writing Terraform HCL configuration files
- AWS core networking — VPC, subnets, internet gateway, route tables
- Security groups as cloud firewalls
- Infrastructure as Code principles — repeatable, version controlled infrastructure
- Terraform state management
- Using variables and outputs in Terraform