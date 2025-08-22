# EKS Node Group Management Scripts

This document provides comprehensive documentation for two powerful scripts designed to help you manage Amazon EKS node groups effectively.

## Table of Contents

1. [Overview](#overview)
2. [Script 1: collect-eks-nodegroup-config.sh](#script-1-collect-eks-nodegroup-configsh)
3. [Script 2: create-self-managed-nodegroup.sh](#script-2-create-self-managed-nodegroupsh)
4. [Workflow Examples](#workflow-examples)
5. [Best Practices](#best-practices)
6. [Troubleshooting](#troubleshooting)

---

## Overview

These scripts provide a complete solution for EKS node group management:

- **Collection Script**: Comprehensive audit and documentation of existing EKS cluster configurations
- **Creation Script**: Clone and customize self-managed node groups based on existing configurations

### Prerequisites

- AWS CLI configured with appropriate permissions
- `kubectl` installed and configured (for Kubernetes data collection)
- `jq` installed for JSON processing
- Bash shell environment

### Required AWS Permissions

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "eks:DescribeCluster",
                "eks:ListAddons",
                "eks:DescribeAddon",
                "eks:ListNodegroups",
                "eks:DescribeNodegroup",
                "autoscaling:DescribeAutoScalingGroups",
                "autoscaling:DescribePolicies",
                "autoscaling:CreateAutoScalingGroup",
                "ec2:DescribeInstances",
                "ec2:DescribeSecurityGroups",
                "ec2:DescribeLaunchTemplates",
                "ec2:DescribeLaunchTemplateVersions",
                "ec2:DescribeImages",
                "ec2:CreateLaunchTemplate",
                "iam:GetInstanceProfile",
                "iam:GetRole",
                "iam:ListAttachedRolePolicies",
                "iam:ListRolePolicies"
            ],
            "Resource": "*"
        }
    ]
}
```

---

## Script 1: collect-eks-nodegroup-config.sh

### Purpose

Comprehensive EKS cluster configuration collector that gathers detailed information about:
- Cluster configuration and security groups
- Managed and self-managed node groups
- EKS add-ons and their configurations
- IAM roles and policies (including IRSA)
- Kubernetes workloads and service accounts
- Security group rules and network policies

### Usage

```bash
./01-collect-eks-nodegroup-config.sh -c CLUSTER_NAME -r REGION [OPTIONS]
```

### Parameters

| Parameter | Required | Description | Example |
|-----------|----------|-------------|---------|
| `-c, --cluster` | ✅ | EKS cluster name | `my-cluster` |
| `-r, --region` | ✅ | AWS region | `us-east-1` |
| `-o, --output` | ❌ | Output directory | `./my-backup` |
| `-p, --profile` | ❌ | AWS profile name | `production` |
| `-h, --help` | ❌ | Show help message | - |

### Examples

```bash
# Basic collection
./01-collect-eks-nodegroup-config.sh -c my-cluster -r us-east-1

# With custom output directory and AWS profile
./01-collect-eks-nodegroup-config.sh \
  -c production-cluster \
  -r us-west-2 \
  -p production \
  -o /backup/eks-configs

# Help
./01-collect-eks-nodegroup-config.sh --help
```

### Output Structure

The script creates a timestamped directory with the following structure:

```
eks-nodegroup-config-YYYYMMDD-HHMMSS/
├── SUMMARY.md                          # Comprehensive summary report
├── cluster-details.json               # EKS cluster configuration
├── cluster-addons.json               # List of installed add-ons
├── addons/                           # Detailed add-on configurations
│   ├── aws-ebs-csi-driver.json
│   ├── coredns.json
│   └── vpc-cni.json
├── managed-nodegroups/               # Managed node group details
│   └── my-nodegroup.json
├── asgs/                            # Auto Scaling Group configurations
│   ├── my-asg.json
│   ├── my-asg-policies.json
│   ├── my-asg-launch-template.json
│   └── my-asg-launch-template-version.json
├── security-groups/                 # Security group configurations
│   └── sg-12345678.json
├── iam/                            # IAM roles and policies
│   ├── role-my-node-role.json
│   ├── role-my-node-role-attached-policies.json
│   └── instance-profile-my-profile.json
└── kubernetes/                     # Kubernetes resources
    ├── nodes.yaml
    ├── serviceaccounts.json
    ├── deployments.json
    └── networkpolicies.json
```

### Summary Report Features

The generated `SUMMARY.md` includes:

#### 1. EKS Cluster Configuration
- EKS version and cluster IAM role
- Security groups and VPC configuration
- Endpoint access settings
- Cluster IAM role policies

#### 2. Managed Node Groups
- Node group status and configuration
- Instance types and scaling settings
- Associated Auto Scaling Groups
- IAM roles and security groups
- Detailed configuration tables

#### 3. Self-Managed Node Groups
- Auto Scaling Group configurations
- Launch template details
- IAM roles and policies
- Security group associations

#### 4. EKS Add-ons
- Add-on versions and status
- Service account roles and policies
- Configuration details in table format
- Available versions

#### 5. Node Security Group Rules
- Detailed ingress and egress rules
- Protocol, port, and source information
- Security group relationships
- Node group associations

#### 6. Kubernetes Workloads
- Deployments and service accounts
- IRSA roles and policies
- Service account to IAM role mapping
- Network policies

### Key Features

- **Comprehensive Coverage**: Collects both AWS and Kubernetes-level information
- **Security Focus**: Detailed IAM and security group analysis
- **IRSA Support**: Complete IRSA role and policy mapping
- **Table Format**: Clean, readable summary tables
- **Relationship Mapping**: Shows connections between components
- **Error Handling**: Graceful handling of missing permissions or resources

---

## Script 2: create-self-managed-nodegroup.sh

### Purpose

Creates new self-managed EKS node groups based on existing configurations with customizable parameters. Perfect for:
- Testing new AMI versions
- Scaling with different instance types
- Creating environment-specific variations
- Blue-green node group deployments

### Usage

```bash
./06-clone-self-managed-nodegroup.sh -s SOURCE_CONFIG_DIR -c CLUSTER_NAME -r REGION [OPTIONS]
```

### Parameters

#### Required Parameters
| Parameter | Description | Example |
|-----------|-------------|---------|
| `-s, --source-config` | Source configuration directory | `./eks-nodegroup-config-20250816-194323` |
| `-c, --cluster` | EKS cluster name | `my-cluster` |
| `-r, --region` | AWS region | `us-east-1` |

#### Source Selection
| Parameter | Description | Default | Example |
|-----------|-------------|---------|---------|
| `--source-asg` | Source ASG name to clone | Interactive selection | `my-nodegroup-asg` |

#### Customization Options
| Parameter | Description | Default | Example |
|-----------|-------------|---------|---------|
| `-a, --asg-name` | New ASG name | `original-name-v2` | `my-new-nodegroup` |
| `-l, --launch-template` | New launch template name | `original-name-v2` | `my-new-template` |
| `-n, --node-name` | New node name prefix | `original-name-v2` | `my-new-node` |
| `-i, --ami-id` | New AMI ID | Latest EKS-optimized AMI | `ami-12345678` |
| `-t, --instance-type` | New instance type | Keep original | `t3.large` |

#### Scaling Options
| Parameter | Description | Default | Example |
|-----------|-------------|---------|---------|
| `--min-size` | Minimum size | Keep original | `2` |
| `--max-size` | Maximum size | Keep original | `10` |
| `--desired-size` | Desired size | Keep original | `5` |

#### Other Options
| Parameter | Description | Example |
|-----------|-------------|---------|
| `-p, --profile` | AWS profile name | `production` |
| `--list-asgs` | List available ASGs in config and exit | - |
| `--dry-run` | Show what would be created | - |
| `-h, --help` | Show help message | - |

### Examples

#### Basic Usage

```bash
# List available ASGs in configuration
./06-clone-self-managed-nodegroup.sh \
  -s ./eks-nodegroup-config-20250816-194323 \
  --list-asgs

# Interactive selection (will prompt to choose ASG)
./06-clone-self-managed-nodegroup.sh \
  -s ./eks-nodegroup-config-20250816-194323 \
  -c test-eks-v133 \
  -r us-west-2 \
  --dry-run

# Clone specific ASG directly
./06-clone-self-managed-nodegroup.sh \
  -s ./eks-nodegroup-config-20250816-194323 \
  -c test-eks-v133 \
  -r us-west-2 \
  --source-asg my-nodegroup-asg
```

#### Advanced Customization

```bash
# Create with larger instances and more capacity
./06-clone-self-managed-nodegroup.sh \
  -s ./eks-nodegroup-config-20250816-194323 \
  -c production-cluster \
  -r us-east-1 \
  --source-asg production-nodegroup-asg \
  -t m5.xlarge \
  --min-size 3 \
  --max-size 15 \
  --desired-size 6 \
  -p production

# Custom naming and specific AMI
./06-clone-self-managed-nodegroup.sh \
  -s ./eks-nodegroup-config-20250816-194323 \
  -c test-cluster \
  -r us-west-2 \
  --source-asg gpu-nodegroup-asg \
  -a "gpu-nodegroup-v2" \
  -l "gpu-launch-template-v2" \
  -n "gpu-node-v2" \
  -i "ami-gpu-optimized" \
  -t "g4dn.xlarge"
```

### What Gets Created

#### 1. Launch Template
- **Name**: Customizable or auto-generated (`original-name-v2`)
- **AMI**: Latest EKS-optimized AMI or custom AMI
- **Instance Type**: Customizable or inherited
- **Security Groups**: Inherited from source
- **IAM Instance Profile**: Inherited from source
- **User Data**: Inherited bootstrap script
- **Tags**: Proper Kubernetes cluster tags

#### 2. Auto Scaling Group
- **Name**: Customizable or auto-generated
- **Launch Template**: References the created template
- **Scaling Configuration**: Customizable or inherited
- **Subnets**: Inherited from source
- **Tags**: Proper cluster and node identification

### What Gets Reused

The script intelligently reuses critical configuration:

- ✅ **IAM Instance Profile**: Maintains same permissions
- ✅ **Security Groups**: Preserves network security
- ✅ **Subnets**: Uses same VPC configuration
- ✅ **User Data**: Keeps bootstrap script intact
- ✅ **Cluster Tags**: Maintains cluster association
- ✅ **Metadata Options**: Preserves security settings

### ASG Selection

When you have multiple self-managed node groups in your cluster, the script provides flexible ways to select which one to clone:

#### 1. List Available ASGs
```bash
# See all available ASGs in the configuration
./06-clone-self-managed-nodegroup.sh \
  -s ./eks-nodegroup-config-20250816-194323 \
  --list-asgs

# Output:
# Available ASGs in ./eks-nodegroup-config-20250816-194323:
#   nodegroup-1-asg
#   nodegroup-2-asg
#   spot-nodegroup-asg
```

#### 2. Interactive Selection
If you don't specify `--source-asg`, the script will prompt you to choose:

```bash
./06-clone-self-managed-nodegroup.sh \
  -s ./eks-nodegroup-config-20250816-194323 \
  -c my-cluster \
  -r us-west-2

# Output:
# Found 3 ASGs in configuration:
#   1. nodegroup-1-asg
#   2. nodegroup-2-asg  
#   3. spot-nodegroup-asg
# Select ASG to clone (1-3): 2
# ✓ Selected source ASG: nodegroup-2-asg
```

#### 3. Direct Selection
Specify the exact ASG name to clone:

```bash
./06-clone-self-managed-nodegroup.sh \
  -s ./eks-nodegroup-config-20250816-194323 \
  -c my-cluster \
  -r us-west-2 \
  --source-asg nodegroup-2-asg
```

#### 4. Single ASG Auto-Selection
If there's only one ASG in the configuration, it will be selected automatically without prompting.

### Safety Features

#### Dry Run Mode
```bash
# Always test first
./06-clone-self-managed-nodegroup.sh \
  -s ./config-dir \
  -c my-cluster \
  -r us-east-1 \
  --dry-run
```

#### Confirmation Prompt
The script asks for confirmation before creating resources:
```
Do you want to create the new node group? (y/N):
```

#### Validation
- AWS CLI access verification
- Source configuration validation
- Parameter validation
- Resource naming conflict detection

---

## Workflow Examples

### Complete Node Group Migration Workflow

#### Step 1: Collect Current Configuration
```bash
# Collect current cluster configuration
./01-collect-eks-nodegroup-config.sh \
  -c production-cluster \
  -r us-east-1 \
  -p production \
  -o ./backup-$(date +%Y%m%d)
```

#### Step 2: Analyze Configuration
Review the generated `SUMMARY.md` to understand:
- Current node group configurations
- Security group rules
- IAM roles and policies
- IRSA mappings

#### Step 3: Select Source ASG
```bash
# List available ASGs to choose from
./06-clone-self-managed-nodegroup.sh \
  -s ./backup-20250816 \
  --list-asgs
```

#### Step 4: Test New Configuration
```bash
# Test with dry run (specify source ASG)
./06-clone-self-managed-nodegroup.sh \
  -s ./backup-20250816 \
  -c production-cluster \
  -r us-east-1 \
  --source-asg production-main-asg \
  -t m5.2xlarge \
  --min-size 2 \
  --max-size 10 \
  --desired-size 4 \
  -p production \
  --dry-run
```

#### Step 5: Create New Node Group
```bash
# Create new node group
./06-clone-self-managed-nodegroup.sh \
  -s ./backup-20250816 \
  -c production-cluster \
  -r us-east-1 \
  --source-asg production-main-asg \
  -t m5.2xlarge \
  --min-size 2 \
  --max-size 10 \
  --desired-size 4 \
  -p production
```

#### Step 6: Verify and Migrate
```bash
# Monitor new nodes
kubectl get nodes -w

# Drain old nodes (when ready)
kubectl drain <old-node-name> --ignore-daemonsets --delete-emptydir-data

# Delete old node group (when migration complete)
aws autoscaling delete-auto-scaling-group \
  --auto-scaling-group-name old-nodegroup \
  --force-delete
```

### AMI Update Workflow

```bash
# 1. Collect current config
./01-collect-eks-nodegroup-config.sh -c my-cluster -r us-east-1

# 2. List available ASGs
./06-clone-self-managed-nodegroup.sh \
  -s ./eks-nodegroup-config-* \
  --list-asgs

# 3. Create with new AMI
./06-clone-self-managed-nodegroup.sh \
  -s ./eks-nodegroup-config-* \
  -c my-cluster \
  -r us-east-1 \
  --source-asg my-current-nodegroup-asg \
  -i ami-new-version \
  -a "nodegroup-new-ami"

# 4. Gradually migrate workloads
# 5. Remove old node group when ready
```

---

## Best Practices

### Security

1. **Use IAM Roles**: Never embed AWS credentials in scripts
2. **Least Privilege**: Grant minimal required permissions
3. **Profile Separation**: Use different AWS profiles for different environments
4. **Backup Configurations**: Always collect configuration before changes

### Operations

1. **Dry Run First**: Always use `--dry-run` to preview changes
2. **Gradual Migration**: Don't replace all nodes at once
3. **Monitor Resources**: Watch node status during transitions
4. **Tag Consistently**: Use proper naming conventions
5. **Document Changes**: Keep records of configuration changes

### Performance

1. **Right-Size Instances**: Choose appropriate instance types for workloads
2. **Scaling Configuration**: Set appropriate min/max/desired values
3. **Subnet Distribution**: Ensure nodes are distributed across AZs
4. **Resource Limits**: Monitor CPU and memory usage

### Cost Optimization

1. **Instance Types**: Use cost-effective instance types when possible
2. **Spot Instances**: Consider spot instances for non-critical workloads
3. **Auto Scaling**: Configure proper scaling policies
4. **Resource Cleanup**: Remove unused resources promptly

---

## Troubleshooting

### Common Issues

#### Permission Errors
```bash
# Error: Cannot access AWS CLI
# Solution: Check AWS credentials and permissions
aws sts get-caller-identity
aws configure list
```

#### Missing Dependencies
```bash
# Error: jq: command not found
# Solution: Install jq
# macOS: brew install jq
# Ubuntu: sudo apt-get install jq
# Amazon Linux: sudo yum install jq
```

#### Kubectl Access Issues
```bash
# Error: Cannot access Kubernetes cluster
# Solution: Update kubeconfig
aws eks update-kubeconfig --region us-east-1 --name my-cluster
```

#### Launch Template Creation Fails
```bash
# Error: Launch template already exists
# Solution: Use different name or delete existing template
aws ec2 delete-launch-template --launch-template-name existing-template
```

### Debugging Tips

1. **Enable Verbose Output**: Use AWS CLI with `--debug` flag
2. **Check Logs**: Review script output for specific error messages
3. **Validate JSON**: Use `jq` to validate collected JSON files
4. **Test Permissions**: Use AWS CLI commands manually to test access
5. **Check Quotas**: Ensure you haven't hit AWS service limits

### Recovery Procedures

#### Failed Node Group Creation
```bash
# Clean up failed resources
aws autoscaling delete-auto-scaling-group --auto-scaling-group-name failed-asg
aws ec2 delete-launch-template --launch-template-name failed-template
```

#### Rollback Strategy
```bash
# If new nodes have issues, scale down new ASG
aws autoscaling update-auto-scaling-group \
  --auto-scaling-group-name new-nodegroup \
  --desired-capacity 0

# Scale up original ASG
aws autoscaling update-auto-scaling-group \
  --auto-scaling-group-name original-nodegroup \
  --desired-capacity 3
```

---

## Support and Maintenance

### Script Updates

Keep scripts updated for:
- New AWS CLI versions
- EKS API changes
- Security improvements
- Feature enhancements

### Monitoring

Regular monitoring should include:
- Node health and capacity
- Security group rule changes
- IAM role policy updates
- Add-on version updates

### Backup Strategy

Recommended backup approach:
1. **Weekly Configuration Collection**: Automated collection of cluster configs
2. **Change Documentation**: Record all modifications
3. **Version Control**: Store configurations in Git
4. **Disaster Recovery**: Maintain recovery procedures

---

## Conclusion

These scripts provide a comprehensive solution for EKS node group management, from detailed configuration collection to flexible node group creation. They enable:

- **Operational Excellence**: Detailed visibility into cluster configurations
- **Security**: Comprehensive IAM and security group analysis
- **Flexibility**: Easy customization and cloning of node groups
- **Safety**: Dry-run capabilities and validation checks
- **Efficiency**: Automated collection and creation processes

Use these tools to maintain, migrate, and optimize your EKS clusters with confidence.