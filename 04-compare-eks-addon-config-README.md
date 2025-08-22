# EKS Add-on Configuration Comparison Script

## Overview

The `compare-eks-addon-config.sh` script compares EKS cluster configurations before and after add-on upgrades to ensure custom configurations are preserved and identify any unexpected changes.

## Features

### 🔍 **Comprehensive Comparison**
- **EKS Managed Add-ons**: Versions, configurations, and schemas
- **Kubernetes Resources**: DaemonSets, Deployments, ConfigMaps, Services
- **Custom Resource Definitions (CRDs)**: All cluster CRDs and custom resources
- **Node Groups**: Managed node groups and Auto Scaling Groups
- **IAM Roles & Policies**: Including IRSA roles and permissions
- **Security Groups**: Network rules and configurations

### 📊 **Multiple Output Formats**
- **Text Report**: Human-readable summary with statistics
- **HTML Report**: Interactive web-based report with styling
- **JSON Report**: Machine-readable structured data
- **Detailed Diffs**: Individual diff files for each changed component

### 🎯 **Key Benefits**
- **Detect Configuration Drift**: Identify unintended changes after upgrades
- **Preserve Custom Settings**: Ensure custom configurations aren't lost
- **Audit Trail**: Complete record of what changed during upgrades
- **Troubleshooting**: Detailed diffs help identify root causes of issues

## Usage

### Basic Usage
```bash
./04-compare-eks-addon-config.sh -b BEFORE_DIR -a AFTER_DIR
```

### Advanced Usage
```bash
# Generate HTML report with verbose output
./04-compare-eks-addon-config.sh \
  -b ./eks-config-before-upgrade \
  -a ./eks-config-after-upgrade \
  -f html \
  -o ./upgrade-comparison \
  -v

# Generate JSON report for automation
./04-compare-eks-addon-config.sh \
  -b ./config-backup-20250816-193130 \
  -a ./config-backup-20250816-235819 \
  -f json \
  -o ./api-comparison
```

### Parameters

| Parameter | Required | Description | Default |
|-----------|----------|-------------|---------|
| `-b, --before` | ✅ | Directory with configuration before upgrade | - |
| `-a, --after` | ✅ | Directory with configuration after upgrade | - |
| `-o, --output` | ❌ | Output directory for comparison report | `./config-comparison-TIMESTAMP` |
| `-f, --format` | ❌ | Output format: text\|json\|html | `text` |
| `-v, --verbose` | ❌ | Show all comparisons (including unchanged) | `false` |
| `-h, --help` | ❌ | Show help message | - |

## Workflow Integration

### 1. Pre-Upgrade Configuration Backup
```bash
# Before upgrade
./01-collect-eks-nodegroup-config.sh -c my-cluster -r us-east-1 -o ./config-before-upgrade
```

### 2. Perform Add-on Upgrade
```bash
# Upgrade add-on (example)
aws eks update-addon \
  --cluster-name my-cluster \
  --addon-name vpc-cni \
  --addon-version v1.20.1-eksbuild.1
```

### 3. Post-Upgrade Configuration Backup
```bash
# After upgrade
./01-collect-eks-nodegroup-config.sh -c my-cluster -r us-east-1 -o ./config-after-upgrade
```

### 4. Compare Configurations
```bash
# Compare and generate report
./04-compare-eks-addon-config.sh \
  -b ./config-before-upgrade \
  -a ./config-after-upgrade \
  -f html \
  -v
```

## Output Structure

```
config-comparison-YYYYMMDD-HHMMSS/
├── comparison-report.{text|html|json}     # Main comparison report
├── comparison-results.json               # Structured comparison data
├── key-differences.txt                   # Summary of critical changes
├── *-diff.txt                           # Individual diff files for changed items
└── [component-name]-diff.txt            # Detailed diffs for each changed component
```

## Understanding Results

### Status Types
- **unchanged**: No differences detected
- **changed**: Configuration differences found
- **added**: New component added in after configuration
- **removed**: Component removed in after configuration
- **error**: Comparison failed (file parsing issues)

### Key Indicators

#### ✅ **Safe Changes** (Expected)
- Add-on version updates
- Timestamp changes (createdAt, modifiedAt)
- Resource version increments
- New optional fields added by AWS

#### ⚠️ **Review Required** (Potentially Important)
- Environment variable changes in DaemonSets/Deployments
- Resource limit/request modifications
- ConfigMap content changes
- IAM policy modifications

#### 🚨 **Critical Changes** (Investigate Immediately)
- Custom configuration values removed
- Security group rule changes
- IAM role permission reductions
- CRD definition changes

## Real-World Examples

### Example 1: VPC-CNI Upgrade
```bash
# Detected changes in VPC-CNI upgrade from v1.19.3 to v1.20.1
[DIFF] △ Changes detected: Add-on: vpc-cni
[DIFF] △ Changes detected: K8s Resource: vpc-cni-daemonset

# Key differences found:
## VPC-CNI Version Change
Before: v1.19.3-eksbuild.1
After: v1.20.1-eksbuild.1

## VPC-CNI DaemonSet Environment Variables
+ ENABLE_NETWORK_POLICY_CONTROLLER=false  # New environment variable added
```

### Example 2: CoreDNS Configuration Preservation
```bash
# Custom CoreDNS configuration preserved during upgrade
[SUCCESS] ✓ No changes: K8s Resource: coredns-configmap
[DIFF] △ Changes detected: Add-on: coredns

# Only version changed, custom Corefile preserved
## CoreDNS Version Change
Before: v1.11.3-eksbuild.1
After: v1.11.4-eksbuild.2
```

### Example 3: Unexpected Configuration Loss
```bash
# Custom environment variables lost during upgrade
[DIFF] △ Changes detected: K8s Resource: vpc-cni-daemonset

# Environment variable changes detected:
- ENABLE_PREFIX_DELEGATION=true   # Custom setting lost!
+ ENABLE_PREFIX_DELEGATION=false  # Reverted to default
```

## Troubleshooting

### Common Issues

#### Missing Dependencies
```bash
# Install required tools
# macOS
brew install jq yq

# Ubuntu/Debian
sudo apt-get install jq
sudo snap install yq

# Amazon Linux
sudo yum install jq
```

#### Permission Issues
```bash
# Ensure script is executable
chmod +x compare-eks-addon-config.sh

# Check directory permissions
ls -la eks-config-before/ eks-config-after/
```

#### Large Diff Files
```bash
# For large clusters, use specific comparisons
./04-compare-eks-addon-config.sh \
  -b ./before \
  -a ./after \
  --format json | jq '.comparisons.eks_addons'
```

## Best Practices

### 1. **Always Compare After Upgrades**
```bash
# Automated upgrade workflow
upgrade_addon() {
  local addon_name="$1"
  local new_version="$2"
  
  # Backup before
  ./01-collect-eks-nodegroup-config.sh -c "$CLUSTER" -r "$REGION" -o "./before-$addon_name"
  
  # Perform upgrade
  aws eks update-addon --cluster-name "$CLUSTER" --addon-name "$addon_name" --addon-version "$new_version"
  
  # Wait for completion
  aws eks wait addon-active --cluster-name "$CLUSTER" --addon-name "$addon_name"
  
  # Backup after
  ./01-collect-eks-nodegroup-config.sh -c "$CLUSTER" -r "$REGION" -o "./after-$addon_name"
  
  # Compare
  ./04-compare-eks-addon-config.sh -b "./before-$addon_name" -a "./after-$addon_name" -f html
}
```

### 2. **Focus on Critical Changes**
```bash
# Filter for important changes only
./04-compare-eks-addon-config.sh -b ./before -a ./after -f json | \
  jq '.comparisons[][] | select(.status == "changed" or .status == "removed")'
```

### 3. **Preserve Custom Configurations**
```bash
# Before upgrade, document custom settings
kubectl get daemonset aws-node -n kube-system -o yaml > custom-vpc-cni-config.yaml

# After upgrade, restore if needed
kubectl patch daemonset aws-node -n kube-system --patch-file custom-vpc-cni-config.yaml
```

### 4. **Automate Validation**
```bash
# CI/CD integration example
if ./04-compare-eks-addon-config.sh -b ./before -a ./after -f json | \
   jq -e '.comparisons[][] | select(.status == "removed")' > /dev/null; then
  echo "ERROR: Critical configurations were removed!"
  exit 1
fi
```

## Integration with EKS Upgrade Process


### Step Integration
1. **Before Step 1** (备份节点组配置): Run initial config collection
2. **After Step 2** (升级插件): Run comparison to verify upgrade success
3. **Before Step 5** (数据平面升级): Compare configurations again
4. **Final Validation**: Comprehensive comparison of entire upgrade process

### Example Integration
```bash
# Step 1: Initial backup (as documented)
./01-collect-eks-nodegroup-config.sh -c test-cluster -r us-east-1 -o ./step1-backup

# Step 2: After add-on upgrade
./01-collect-eks-nodegroup-config.sh -c test-cluster -r us-east-1 -o ./step2-after-addons
./04-compare-eks-addon-config.sh -b ./step1-backup -a ./step2-after-addons -f html

# Step 3: After data plane upgrade  
./01-collect-eks-nodegroup-config.sh -c test-cluster -r us-east-1 -o ./step3-after-dataplane
./04-compare-eks-addon-config.sh -b ./step2-after-addons -a ./step3-after-dataplane -f html

# Final validation
./04-compare-eks-addon-config.sh -b ./step1-backup -a ./step3-after-dataplane -f html -o ./final-comparison
```

## Dependencies

### Required
- `bash` (4.0+)
- `jq` (JSON processing)
- `diff` (text comparison)

### Optional
- `yq` (YAML processing - improves YAML comparison accuracy)

## Limitations

1. **File-based Comparison**: Only compares collected configuration files
2. **Timestamp Sensitivity**: May flag timestamp-only changes as differences
3. **Large Clusters**: May generate many diff files for large clusters
4. **YAML Parsing**: Falls back to text diff if `yq` is not available

## Future Enhancements

- **Semantic Comparison**: Ignore cosmetic differences (timestamps, ordering)
- **Configuration Validation**: Validate configurations against best practices
- **Automated Remediation**: Suggest fixes for detected issues
- **Integration APIs**: REST API for programmatic access
- **Notification Support**: Slack/email alerts for critical changes

---

This comparison script provides essential visibility into EKS configuration changes, ensuring that upgrades don't inadvertently break custom configurations or introduce security issues.