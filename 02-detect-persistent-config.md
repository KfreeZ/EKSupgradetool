# EKS Persistent Configuration Detection Script

## Overview

The `detect-persistent-config.sh` script analyzes EKS cluster configurations to identify custom settings that need to be preserved during add-on upgrades. It detects configurations that differ from AWS defaults and could be lost during upgrades.

## Features

### 🔍 **Comprehensive Analysis**
- **EKS Managed Add-ons**: Custom configuration values vs defaults
- **VPC-CNI Settings**: Environment variables, resource limits, ConfigMaps
- **CoreDNS Configuration**: Replica counts, resource settings, Corefile customizations
- **Kube-proxy Settings**: Resource limits, proxy mode, cluster CIDR
- **CSI Drivers**: Custom resource limits and environment variables
- **IAM Roles & Policies**: Custom managed and inline policies
- **Security Groups**: Non-standard rules and CIDR blocks
- **Custom Resources**: CRD-based configurations

### 📊 **Severity-Based Reporting**
- **Critical**: Must preserve (data loss risk)
- **High**: Should preserve (functionality impact)
- **Medium**: Review and preserve if needed
- **Low**: Optional (cosmetic or non-critical)

### 🛠️ **Analysis and Reporting**
- **Configuration Analysis**: Identifies custom settings that differ from defaults
- **Severity Assessment**: Categorizes findings by importance level
- **Multiple Formats**: Text, JSON, and YAML output formats

## Usage

### Basic Usage
```bash
./02-detect-persistent-config.sh -c CONFIG_DIR
```

### Advanced Usage
```bash
# High-priority findings only
./02-detect-persistent-config.sh -c ./eks-config -s high

# Verbose output with YAML format
./02-detect-persistent-config.sh -c ./eks-config -v -f yaml

# Custom output directory
./02-detect-persistent-config.sh -c ./eks-config -o ./persistence-report

# Single add-on analysis
./02-detect-persistent-config.sh -c ./eks-config -a vpc-cni

# Single add-on with verbose output
./02-detect-persistent-config.sh -c ./eks-config -a coredns -v -f json

# Analyze specific CSI driver only
./02-detect-persistent-config.sh -c ./eks-config -a aws-ebs-csi-driver -s high
```

### Parameters

| Parameter | Required | Description | Default |
|-----------|----------|-------------|---------|
| `-c, --config` | ✅ | EKS configuration directory | - |
| `-o, --output` | ❌ | Output directory | `./persistence-analysis-TIMESTAMP` |
| `-f, --format` | ❌ | Output format: text\|json\|yaml | `text` |
| `-v, --verbose` | ❌ | Show all analysis details | `false` |
| `-s, --severity` | ❌ | Minimum severity: low\|medium\|high\|critical | `medium` |
| `-a, --addon` | ❌ | Analyze specific addon only | - |
| `-h, --help` | ❌ | Show help message | - |

### Supported Add-ons for Single Analysis

| Add-on Name | Description |
|-------------|-------------|
| `vpc-cni` | Amazon VPC CNI plugin for Kubernetes |
| `coredns` | CoreDNS for cluster DNS |
| `kube-proxy` | Kubernetes network proxy |
| `aws-ebs-csi-driver` | Amazon EBS CSI driver |
| `aws-efs-csi-driver` | Amazon EFS CSI driver |
| `aws-mountpoint-s3-csi-driver` | Amazon S3 Mountpoint CSI driver |

## Integration Workflow

### 1. Pre-Upgrade Analysis
```bash
# Collect current configuration
./01-collect-eks-nodegroup-config.sh -c my-cluster -r us-east-1 -o ./current-config

# Analyze for persistent configurations
./02-detect-persistent-config.sh -c ./current-config -s high
```

### 2. Review Findings
```bash
# Review the generated report
cat ./persistence-analysis-*/persistence-recommendations.text

# Check high-priority items
./02-detect-persistent-config.sh -c ./current-config -s high -v

# Focus on specific add-on before upgrade
./02-detect-persistent-config.sh -c ./current-config -a vpc-cni -v
```

### 3. Document Critical Configurations
```bash
# Document findings for manual backup
./02-detect-persistent-config.sh -c ./current-config -s critical -f yaml > ./critical-configs.yaml
```

### 4. Perform Upgrade
```bash
# Upgrade add-ons
aws eks update-addon --cluster-name my-cluster --addon-name vpc-cni --addon-version v1.20.1-eksbuild.1
```

### 5. Post-Upgrade Validation
```bash
# Collect post-upgrade configuration
./01-collect-eks-nodegroup-config.sh -c my-cluster -r us-east-1 -o ./post-upgrade-config

# Compare configurations
./04-compare-eks-addon-config.sh -b ./current-config -a ./post-upgrade-config

# Manually restore configurations if needed based on analysis report
```

## Analysis Categories

### 🔧 **VPC-CNI Analysis**

#### **Environment Variables Checked:**
- `ENABLE_PREFIX_DELEGATION` (default: false)
- `ENABLE_POD_ENI` (default: false)
- `AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG` (default: false)
- `WARM_PREFIX_TARGET` (default: 1)
- `MINIMUM_IP_TARGET` (default: 3)
- And 10+ other critical settings

#### **Resource Settings:**
- CPU/Memory limits and requests
- Custom resource quotas

#### **ConfigMap Data:**
- Custom VPC-CNI configurations

### 🌐 **CoreDNS Analysis**

#### **Deployment Settings:**
- Replica count (default: 2)
- Resource limits (default: 170Mi memory)
- Resource requests (default: 70Mi memory, 100m CPU)

#### **Corefile Customizations:**
- Custom DNS forwarders (e.g., 8.8.8.8, 1.1.1.1)
- Cache settings
- Logging/debug configurations
- Custom plugins

### 🔀 **Kube-proxy Analysis**

#### **Resource Settings:**
- CPU requests (default: 100m)
- Memory requests (default: 64Mi)

#### **Proxy Configuration:**
- IPVS mode vs iptables
- Custom cluster CIDR
- Proxy mode settings

### 💾 **CSI Drivers Analysis**

#### **EBS CSI Driver:**
- Custom resource limits
- Environment variables
- Controller/Node configurations

#### **EFS CSI Driver:**
- Custom configurations
- Resource settings

### 🔐 **IAM Analysis**

#### **Custom Policies:**
- Non-AWS managed policies
- Inline policies
- IRSA role configurations

#### **Policy Examples:**
```json
{
  "PolicyName": "CustomS3Access",
  "PolicyArn": "arn:aws:iam::123456789012:policy/CustomS3Access"
}
```

### 🛡️ **Security Group Analysis**

#### **Custom Rules:**
- Non-standard ports (not 22, 80, 443, 6443, 10250)
- Custom CIDR blocks
- Application-specific rules

## Real-World Examples

### Example 1: VPC-CNI Custom Configuration
```bash
# Detection output
[CUSTOM] VPC-CNI custom setting: ENABLE_PREFIX_DELEGATION=true (default: false)
[CUSTOM] VPC-CNI custom setting: WARM_PREFIX_TARGET=2 (default: 1)

# Recommendation
kubectl patch daemonset aws-node -n kube-system -p='{"spec":{"template":{"spec":{"containers":[{"name":"aws-node","env":[{"name":"ENABLE_PREFIX_DELEGATION","value":"true"}]}]}}}}'
```

### Example 2: CoreDNS Custom Forwarders
```bash
# Detection output
[CUSTOM] CoreDNS custom DNS forwarders detected

# Corefile content
forward . 8.8.8.8 1.1.1.1

# Recommendation
Preserve Corefile configuration during upgrades
```

### Example 3: Custom IAM Policies
```bash
# Detection output
[CUSTOM] IAM role spark-team-a has custom managed policies: SparkGlueAccess, CustomS3Policy

# Recommendation
Ensure custom managed policies are attached during role recreation
```

## Output Structure

```
persistence-analysis-YYYYMMDD-HHMMSS/
├── persistence-recommendations.{text|json|yaml}  # Main analysis report
└── persistence-analysis.json                    # Structured analysis data
```

## Severity Levels

### 🚨 **Critical** (Must Preserve)
- Data loss risk
- Security implications
- Core functionality impact

**Examples:**
- Custom encryption settings
- Critical IAM policies
- Security group rules for production traffic

### ⚠️ **High** (Should Preserve)
- Functionality impact
- Performance implications
- Operational requirements

**Examples:**
- `ENABLE_PREFIX_DELEGATION=true`
- Custom DNS forwarders
- IRSA policies
- Custom resource limits

### 📋 **Medium** (Review and Preserve if Needed)
- Performance tuning
- Monitoring configurations
- Non-critical customizations

**Examples:**
- Cache settings
- Log levels
- Resource requests

### 💡 **Low** (Optional)
- Cosmetic changes
- Development settings
- Non-production configurations

**Examples:**
- Debug logging
- Development-specific settings

## Best Practices

### 1. **Regular Analysis**
```bash
# Weekly configuration analysis
./02-detect-persistent-config.sh -c ./weekly-config-backup -s medium

# Focus on critical add-ons
./02-detect-persistent-config.sh -c ./weekly-config-backup -a vpc-cni -s high
./02-detect-persistent-config.sh -c ./weekly-config-backup -a coredns -s high
```

### 2. **Pre-Upgrade Checklist**
- [ ] Run persistence analysis
- [ ] Review high/critical findings
- [ ] Generate backup scripts
- [ ] Execute backup procedures
- [ ] Document custom configurations

### 3. **Automation Integration**
```bash
# CI/CD pipeline integration
if ./02-detect-persistent-config.sh -c ./config -s critical -f json | jq -e '.analysis[][] | select(.severity == "critical")' > /dev/null; then
  echo "Critical configurations detected - manual review required"
  exit 1
fi
```

### 4. **Documentation**
```bash
# Generate documentation
./02-detect-persistent-config.sh -c ./config -f yaml > ./cluster-custom-configs.yaml
```

## Troubleshooting

### Common Issues

#### Missing yq Tool
```bash
# Install yq for better YAML analysis
# macOS
brew install yq

# Ubuntu/Debian  
sudo snap install yq

# Without yq, the script uses grep fallbacks
```

#### Permission Issues
```bash
# Ensure configuration directory is readable
chmod -R 755 ./eks-config-directory
```

#### Large Configuration Sets
```bash
# Filter by severity to reduce noise
./02-detect-persistent-config.sh -c ./config -s high

# Focus on specific categories
./02-detect-persistent-config.sh -c ./config -f json | jq '.analysis.eks_addons'
```

## Integration with EKS Upgrade Process

This script integrates perfectly with the EKS upgrade workflow:

### Pre-Upgrade (Before Step 1)
```bash
# Analyze current configuration for persistence needs
./02-detect-persistent-config.sh -c ./current-config -s high

# Focus on specific add-on before its upgrade
./02-detect-persistent-config.sh -c ./current-config -a vpc-cni -v
./02-detect-persistent-config.sh -c ./current-config -a aws-ebs-csi-driver -s critical
```

### During Upgrade (Step 2 - Add-on Upgrades)
```bash
# Review critical configurations before upgrade
cat ./persistence-analysis-*/persistence-recommendations.text

# Upgrade add-on
aws eks update-addon --cluster-name $CLUSTER_NAME --addon-name vpc-cni --addon-version v1.20.1-eksbuild.1

# Manually restore configurations if lost (based on analysis report)
```

### Post-Upgrade Validation
```bash
# Verify configurations are preserved
./01-collect-eks-nodegroup-config.sh -c $CLUSTER_NAME -r $REGION -o ./post-upgrade
./04-compare-eks-addon-config.sh -b ./pre-upgrade -a ./post-upgrade
```

## Dependencies

### Required
- `bash` (4.0+)
- `jq` (JSON processing)
- `grep`, `sed`, `awk` (text processing)

### Optional
- `yq` (YAML processing - improves analysis accuracy)

## Limitations

1. **Static Analysis**: Analyzes collected configurations, not live cluster state
2. **Default Knowledge**: Based on known AWS defaults (may need updates)
3. **Custom Logic**: Cannot detect all possible customizations
4. **YAML Dependency**: Some features require `yq` for full functionality

---

This script provides essential visibility into custom configurations that need preservation during EKS upgrades, ensuring that critical customizations aren't lost during the upgrade process.