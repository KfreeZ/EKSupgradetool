# EKS插件兼容性分析脚本使用指南

## 概述

`analyze-addon-compatibility.sh` 是一个智能化的EKS插件兼容性分析工具。该脚本基于AWS官方兼容性矩阵，自动分析当前插件版本与目标EKS版本的兼容性，生成精确的升级决策，实现最小化插件升级的目标。

## 核心功能

### 🎯 智能兼容性分析
- 基于AWS官方兼容性矩阵进行精确分析
- 自动识别兼容和不兼容的插件
- 生成详细的升级决策报告

### 📊 多格式输出
- 支持文本、JSON、YAML格式输出
- 生成可执行的升级脚本
- 提供详细的风险评估

### 🔄 升级路径分析
- 支持单个目标版本分析
- 支持完整升级路径分析
- 阶段性升级决策生成

## 安装要求

### 必需工具
```bash
# AWS CLI v2
aws --version

# jq (JSON处理)
jq --version

# 可选：yq (YAML处理)
yq --version
```

### AWS权限要求
脚本需要以下AWS权限：
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "eks:ListAddons",
                "eks:DescribeAddon",
                "eks:DescribeCluster"
            ],
            "Resource": "*"
        }
    ]
}
```

## 使用方法

### 基本语法
```bash
./03-analyze-addon-compatibility.sh -c CLUSTER_NAME -r REGION -t TARGET_EKS_VERSION [OPTIONS]
```

### 参数说明

#### 必需参数
- `-c, --cluster`: EKS集群名称
- `-r, --region`: AWS区域
- `-t, --target`: 目标EKS版本 (如: 1.28, 1.29, 1.30)

#### 可选参数
- `-p, --path`: 升级路径 (逗号分隔的版本列表)
- `-f, --format`: 输出格式 (text|json|yaml，默认: text)
- `-o, --output`: 输出目录 (默认: ./compatibility-analysis-TIMESTAMP)
- `-v, --verbose`: 详细输出
- `--aws-profile`: 指定AWS配置文件
- `-h, --help`: 显示帮助信息

## 使用示例

### 1. 单个版本兼容性分析
```bash
# 分析集群与EKS 1.28的兼容性
./03-analyze-addon-compatibility.sh -c my-cluster -r us-east-1 -t 1.28

# 使用特定AWS配置文件
./03-analyze-addon-compatibility.sh -c my-cluster -r us-east-1 -t 1.30 --aws-profile production
```

### 2. 完整升级路径分析
```bash
# 分析从1.27到1.30的完整升级路径
./03-analyze-addon-compatibility.sh -c my-cluster -r us-east-1 -p "1.27,1.28,1.29,1.30"

# 生成JSON格式报告
./03-analyze-addon-compatibility.sh -c my-cluster -r us-east-1 -p "1.27,1.28,1.29,1.30" -f json
```

### 3. 详细分析模式
```bash
# 启用详细输出，指定输出目录
./03-analyze-addon-compatibility.sh -c my-cluster -r us-east-1 -t 1.29 -v -o ./analysis-results
```

## 输出说明

### 控制台输出示例
```
[INFO] Starting EKS add-on compatibility analysis
[INFO] Cluster: my-cluster
[INFO] Region: us-east-1
[INFO] Target EKS Version: 1.28

[INFO] Analyzing compatibility for EKS 1.28
==================================================
[✅ COMPATIBLE] vpc-cni v1.15.0-eksbuild.1 is compatible with EKS 1.28 (v1.13.4~v1.19.0)
[✅ COMPATIBLE] coredns v1.10.1-eksbuild.2 is compatible with EKS 1.28 (v1.10.1~v1.11.1)
[❌ UPGRADE_REQUIRED] aws-ebs-csi-driver v1.15.0-eksbuild.1 is NOT compatible with EKS 1.28 (requires v1.19.0~v1.46.0)
[INFO]   → Recommended upgrade to: v1.19.0-eksbuild.1 (Risk: MEDIUM)

[INFO] === UPGRADE DECISION SUMMARY FOR EKS 1.28 ===

[SUCCESS] Add-ons to KEEP (2):
  ✅ vpc-cni: v1.15.0-eksbuild.1
  ✅ coredns: v1.10.1-eksbuild.2

[WARNING] Add-ons to UPGRADE (1):
  ❌ aws-ebs-csi-driver: v1.15.0-eksbuild.1 → v1.19.0-eksbuild.1 (Risk: MEDIUM)
```

### 生成的文件

#### 1. 兼容性分析报告 (JSON)
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "cluster": "my-cluster",
  "region": "us-east-1",
  "analysis": {
    "1.28": [
      {
        "addon": "vpc-cni",
        "current_version": "v1.15.0-eksbuild.1",
        "compatibility_status": "COMPATIBLE",
        "action": "KEEP",
        "target_version": "-",
        "reason": "Current version is within compatibility range (v1.13.4~v1.19.0)",
        "risk_level": "LOW"
      },
      {
        "addon": "aws-ebs-csi-driver",
        "current_version": "v1.15.0-eksbuild.1",
        "compatibility_status": "UPGRADE_REQUIRED",
        "action": "UPGRADE",
        "target_version": "v1.19.0-eksbuild.1",
        "reason": "Current version is outside compatibility range, requires v1.19.0~v1.46.0",
        "risk_level": "MEDIUM"
      }
    ]
  }
}
```

#### 2. 自动生成的升级脚本
```bash
#!/bin/bash
# Auto-generated add-on upgrade script

set -e

CLUSTER_NAME="$1"
REGION="$2"

echo "Upgrading aws-ebs-csi-driver from v1.15.0-eksbuild.1 to v1.19.0-eksbuild.1 (Risk: MEDIUM)..."
aws eks update-addon \
    --cluster-name "$CLUSTER_NAME" \
    --addon-name "aws-ebs-csi-driver" \
    --addon-version "v1.19.0-eksbuild.1" \
    --region "$REGION" \
    --resolve-conflicts OVERWRITE

aws eks wait addon-active \
    --cluster-name "$CLUSTER_NAME" \
    --addon-name "aws-ebs-csi-driver" \
    --region "$REGION"

echo "All add-on upgrades completed successfully!"
```

## 兼容性矩阵

脚本内置了基于AWS官方文档的兼容性矩阵：

| 插件名称 | EKS 1.27 | EKS 1.28 | EKS 1.29 | EKS 1.30 |
|---------|----------|----------|----------|----------|
| **vpc-cni** | v1.12.5~v1.18.5 | v1.13.4~v1.19.0 | v1.15.1~v1.20.0 | v1.16.0~v1.20.1 |
| **coredns** | v1.9.3~v1.10.1 | v1.10.1~v1.11.1 | v1.10.1~v1.11.3 | v1.11.1~v1.11.4 |
| **kube-proxy** | v1.25.6~v1.27.16 | v1.26.2~v1.28.8 | v1.27.1~v1.29.7 | v1.28.2~v1.30.6 |
| **aws-ebs-csi-driver** | v1.11.5~v1.46.0 | v1.19.0~v1.46.0 | v1.25.0~v1.46.0 | v1.28.0~v1.46.0 |
| **aws-efs-csi-driver** | v1.5.8~v2.1.10 | v1.7.0~v2.1.10 | v2.0.0~v2.1.10 | v2.0.4~v2.1.10 |

## 风险等级说明

### 🟢 LOW (低风险)
- 小版本升级 (如 v1.15.0 → v1.15.1)
- 配置兼容性好，影响最小
- 建议：标准升级流程

### 🟡 MEDIUM (中等风险)
- 中等版本跨度 (如 v1.15.0 → v1.19.0)
- 可能影响部分配置
- 建议：重点备份配置，升级后验证

### 🔴 HIGH (高风险)
- 大版本升级 (如 v1.x → v2.x)
- 可能破坏自定义配置
- 建议：详细测试，准备回滚方案

## 集成到升级流程

### 在EKS升级方案中的使用

#### 阶段零：配置收集与兼容性分析
```bash
# 1. 分析完整升级路径
./03-analyze-addon-compatibility.sh -c my-cluster -r us-east-1 -p "1.27,1.28,1.29,1.30" -f json -o ./upgrade-analysis

# 2. 生成每个阶段的升级决策报告
ls ./upgrade-analysis/
# - compatibility-analysis.json
# - upgrade-addons-eks-1.28.sh
# - upgrade-addons-eks-1.29.sh  
# - upgrade-addons-eks-1.30.sh
```

#### 阶段二：控制面升级前插件兼容性处理 (1.27 → 1.28)
```bash
# 1. 执行兼容性检查
./03-analyze-addon-compatibility.sh -c my-cluster -r us-east-1 -t 1.28 -v

# 2. 执行必要的插件升级
./03-upgrade-analysis/upgrade-addons-eks-1.28.sh my-cluster us-east-1

# 3. 验证升级结果
./03-analyze-addon-compatibility.sh -c my-cluster -r us-east-1 -t 1.28
```

## 故障排除

### 常见问题

#### 1. AWS权限不足
```
[ERROR] AWS credentials not configured or invalid
```
**解决方案**：
```bash
# 配置AWS凭证
aws configure

# 或使用特定配置文件
export AWS_PROFILE=your-profile
```

#### 2. jq未安装
```
[ERROR] jq is required but not installed
```
**解决方案**：
```bash
# macOS
brew install jq

# Ubuntu/Debian
sudo apt-get install jq

# CentOS/RHEL
sudo yum install jq
```

#### 3. 集群不存在或无权限访问
```
[ERROR] Failed to retrieve add-on versions
```
**解决方案**：
- 检查集群名称和区域是否正确
- 确认AWS凭证有访问该集群的权限
- 验证集群状态是否正常

#### 4. 插件版本获取失败
```
[WARNING] No managed add-ons found in cluster
```
**可能原因**：
- 集群使用自管理插件而非AWS管理插件
- 插件尚未安装
- 权限不足

## 最佳实践

### 1. 升级前准备
```bash
# 1. 备份当前配置
./01-collect-eks-nodegroup-config.sh -c my-cluster -r us-east-1

# 2. 分析兼容性
./03-analyze-addon-compatibility.sh -c my-cluster -r us-east-1 -t 1.28 -v

# 3. 检测持久化配置
./02-detect-persistent-config.sh -c my-cluster -r us-east-1
```

### 2. 分阶段执行
- 每次只升级一个EKS版本
- 先处理插件兼容性，再升级控制面
- 每个阶段完成后进行验证

### 3. 风险控制
- 高风险插件升级前在测试环境验证
- 保留升级脚本和配置备份
- 准备回滚方案

### 4. 监控和验证
```bash
# 升级后验证插件状态
aws eks describe-addon --cluster-name my-cluster --addon-name vpc-cni --region us-east-1

# 检查集群健康状态
kubectl get nodes
kubectl get pods -A
```

## 版本更新

脚本的兼容性矩阵基于AWS官方文档，建议定期更新：

1. 检查AWS官方文档更新
2. 更新脚本中的兼容性矩阵
3. 测试新版本兼容性
4. 更新推荐版本

## 支持和反馈

如有问题或建议，请：
1. 检查本文档的故障排除部分
2. 查看脚本的详细输出 (`-v` 参数)
3. 提供具体的错误信息和环境详情

---

**注意**：使用前请确保理解升级流程和风险。