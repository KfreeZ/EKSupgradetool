# EKS 配置收集脚本使用指南

## 概述

`01-collect-eks-config.sh` 是一个全面的 EKS 集群配置收集工具，专门设计用于收集和备份 EKS 集群的完整配置信息。该脚本能够自动收集集群、节点组、插件、安全组、IAM 角色等所有相关配置，为集群升级、迁移或故障排除提供详细的配置快照。

## 核心功能

### ⚡ 大规模集群优化
- **性能优化**：默认跳过耗时的节点详细描述收集
- **智能收集**：重点收集系统级部署，避免全命名空间扫描
- **可选详细模式**：通过 `--detailed-nodes` 参数启用完整收集
- **快速执行**：针对大规模集群进行了性能优化

### 🎯 全面配置收集
- **EKS 集群信息**：集群详情、版本、端点配置
- **托管插件**：所有 EKS 托管插件的详细配置和版本信息
- **插件配置**：插件的配置架构、当前配置值和可用版本
- **Kubernetes 资源**：插件相关的 Kubernetes 资源（DaemonSet、ConfigMap 等）
- **自定义资源**：CRD 和自定义资源实例
- **节点组**：托管和自管理节点组的完整配置
- **Auto Scaling Groups**：ASG 配置、启动模板和扩缩策略
- **EC2 实例**：集群相关的 EC2 实例信息
- **安全组**：网络安全配置和规则
- **IAM 角色**：节点角色、IRSA 角色和相关策略

### 📊 智能分析和报告
- 自动生成详细的 Markdown 摘要报告
- 按类别组织配置信息
- 提供配置文件结构说明
- 包含下一步操作建议

## 使用方法

### 基本语法
```bash
./01-collect-eks-config.sh -c CLUSTER_NAME -r REGION [OPTIONS]
```

### 参数说明

#### 必需参数
| 参数 | 描述 | 示例 |
|------|------|------|
| `-c, --cluster` | EKS 集群名称 | `my-cluster` |
| `-r, --region` | AWS 区域 | `us-east-1` |

#### 可选参数
| 参数 | 描述 | 默认值 | 示例 |
|------|------|--------|------|
| `-o, --output` | 输出目录 | `./eks-nodegroup-config-TIMESTAMP` | `/backup/cluster-config` |
| `-p, --profile` | AWS 配置文件名称 | 默认配置文件 | `production` |
| `--detailed-nodes` | 包含详细节点描述（大集群较慢） | 关闭 | - |
| `-h, --help` | 显示帮助信息 | - | - |

## 使用示例

### 基本使用
```bash
# 收集集群配置到默认目录
./01-collect-eks-config.sh -c my-cluster -r us-east-1

# 使用特定 AWS 配置文件
./01-collect-eks-config.sh -c production-cluster -r us-west-2 -p production

# 指定自定义输出目录
./01-collect-eks-config.sh -c my-cluster -r us-east-1 -o /backup/eks-configs

# 包含详细节点信息（适用于小集群）
./01-collect-eks-config.sh -c my-cluster -r us-east-1 --detailed-nodes
```

### 高级使用
```bash
# 生产环境完整备份
./01-collect-eks-config.sh \
  -c production-cluster \
  -r us-east-1 \
  -p production \
  -o /backup/production-$(date +%Y%m%d)

# 多区域集群备份
for region in us-east-1 us-west-2; do
  ./01-collect-eks-config.sh \
    -c my-cluster \
    -r $region \
    -o ./backup-$region-$(date +%Y%m%d)
done
```

## 输出结构

脚本会创建一个带时间戳的目录，包含以下结构：

```
eks-nodegroup-config-YYYYMMDD-HHMMSS/
├── SUMMARY.md                          # 详细摘要报告
├── cluster-details.json               # EKS 集群配置
├── cluster-addons.json               # 托管插件列表
├── addons/                           # EKS 托管插件详情
│   ├── vpc-cni.json
│   ├── coredns.json
│   ├── kube-proxy.json
│   └── aws-ebs-csi-driver.json
├── addon-configs/                    # 插件配置架构
│   ├── vpc-cni-config-schema.json
│   ├── vpc-cni-current-config.json
│   └── vpc-cni-available-versions.json
├── addon-k8s-resources/              # 插件 Kubernetes 资源
│   ├── vpc-cni-daemonset.yaml
│   ├── vpc-cni-configmap.yaml
│   ├── coredns-deployment.yaml
│   └── coredns-configmap.yaml
├── crds/                            # 自定义资源定义
│   ├── all-crds.yaml
│   └── csidrivers.storage.k8s.io.yaml
├── custom-resources/                # 自定义资源实例
│   ├── csidrivers.yaml
│   └── volumesnapshotclasses.yaml
├── managed-nodegroups/              # 托管节点组
│   └── my-nodegroup.json
├── asgs/                           # 自动扩缩组配置
│   ├── my-asg.json
│   ├── my-asg-policies.json
│   ├── my-asg-launch-template.json
│   └── my-asg-launch-template-version.json
├── security-groups/                # 安全组配置
│   └── sg-12345678.json
├── iam/                           # IAM 角色和策略
│   ├── role-my-node-role.json
│   ├── role-my-node-role-attached-policies.json
│   └── instance-profile-my-profile.json
└── kubernetes/                    # Kubernetes 资源
    ├── nodes.yaml
    ├── serviceaccounts.json
    ├── deployments.json
    └── networkpolicies.json
```

## 收集的信息详解

### 1. EKS 集群信息
- **集群基本配置**：名称、版本、状态、创建时间
- **网络配置**：VPC、子网、安全组、端点访问设置
- **日志配置**：控制平面日志设置
- **加密配置**：密钥管理和加密设置
- **身份验证**：OIDC 提供商配置

### 2. EKS 托管插件
- **插件列表**：所有已安装的托管插件
- **插件详情**：版本、状态、配置值、服务账户角色
- **配置架构**：每个插件的完整配置架构
- **可用版本**：兼容的插件版本列表
- **Kubernetes 资源**：插件创建的实际 K8s 资源

### 3. 节点组配置
- **托管节点组**：完整的节点组配置、实例类型、扩缩设置
- **自管理节点组**：通过 ASG 管理的节点组信息
- **启动模板**：节点启动配置、AMI、用户数据
- **扩缩策略**：自动扩缩规则和策略

### 4. 网络和安全
- **安全组**：入站和出站规则、端口配置
- **网络策略**：Kubernetes 网络策略配置
- **VPC 配置**：子网、路由表、网关配置

### 5. IAM 和权限
- **节点角色**：EC2 实例使用的 IAM 角色
- **IRSA 角色**：服务账户关联的 IAM 角色
- **策略配置**：附加的托管策略和内联策略
- **实例配置文件**：EC2 实例配置文件设置

### 6. 自定义资源
- **CRD 定义**：集群中的自定义资源定义
- **CSI 资源**：存储相关的自定义资源
- **AWS 特定资源**：ALB 控制器等 AWS 集成资源

## 前置要求

### 必需工具
- **AWS CLI**：已配置并具有适当权限
- **jq**：用于 JSON 处理
- **kubectl**（可选）：用于收集 Kubernetes 资源

### 所需权限

脚本需要以下 AWS 权限：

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
                "eks:DescribeAddonConfiguration",
                "eks:DescribeAddonVersions",
                "eks:ListNodegroups",
                "eks:DescribeNodegroup",
                "autoscaling:DescribeAutoScalingGroups",
                "autoscaling:DescribePolicies",
                "ec2:DescribeInstances",
                "ec2:DescribeSecurityGroups",
                "ec2:DescribeLaunchTemplates",
                "ec2:DescribeLaunchTemplateVersions",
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

### Kubernetes 权限（如果使用 kubectl）
- 集群的 `system:masters` 权限或等效的 RBAC 权限
- 能够读取所有命名空间的资源

## 实际使用场景

### 场景一：升级前配置备份
```bash
# 升级前完整备份
./01-collect-eks-config.sh \
  -c production-cluster \
  -r us-east-1 \
  -p production \
  -o ./pre-upgrade-backup-$(date +%Y%m%d)

# 记录备份位置
echo "Pre-upgrade backup: ./pre-upgrade-backup-$(date +%Y%m%d)" >> upgrade-log.txt
```

### 场景二：多环境配置对比
```bash
# 收集开发环境配置
./01-collect-eks-config.sh -c dev-cluster -r us-east-1 -o ./dev-config

# 收集生产环境配置
./01-collect-eks-config.sh -c prod-cluster -r us-east-1 -p production -o ./prod-config

# 使用配置比较工具
./04-compare-eks-addon-config.sh -b ./dev-config -a ./prod-config
```

### 场景三：故障排除和审计
```bash
# 收集当前配置用于故障排除
./01-collect-eks-config.sh \
  -c problematic-cluster \
  -r us-west-2 \
  -o ./troubleshooting-$(date +%Y%m%d-%H%M%S)

# 分析持久化配置
./02-detect-persistent-config.sh -c ./troubleshooting-* -s high
```

### 场景四：定期配置审计
```bash
#!/bin/bash
# 每周配置备份脚本

CLUSTERS=("prod-cluster" "staging-cluster" "dev-cluster")
BACKUP_BASE="/backup/eks-configs"

for cluster in "${CLUSTERS[@]}"; do
    backup_dir="$BACKUP_BASE/$cluster/$(date +%Y%m%d)"
    ./01-collect-eks-config.sh \
      -c "$cluster" \
      -r us-east-1 \
      -p production \
      -o "$backup_dir"
    
    # 保留最近30天的备份
    find "$BACKUP_BASE/$cluster" -type d -mtime +30 -exec rm -rf {} \;
done
```

## 与其他工具的集成

### 与升级流程集成
```bash
# 1. 升级前配置收集
./01-collect-eks-config.sh -c my-cluster -r us-east-1 -o ./pre-upgrade

# 2. 分析兼容性
./03-analyze-addon-compatibility.sh -c my-cluster -r us-east-1 -t 1.29

# 3. 检测持久化配置
./02-detect-persistent-config.sh -c ./pre-upgrade -s high

# 4. 执行升级...

# 5. 升级后配置收集
./01-collect-eks-config.sh -c my-cluster -r us-east-1 -o ./post-upgrade

# 6. 配置对比
./04-compare-eks-addon-config.sh -b ./pre-upgrade -a ./post-upgrade
```

### 与监控系统集成
```bash
# 集成到监控脚本
if ! ./01-collect-eks-config.sh -c "$CLUSTER" -r "$REGION" -o "/tmp/health-check"; then
    echo "CRITICAL: Failed to collect cluster configuration" | \
        logger -t eks-monitor
    exit 1
fi

# 检查关键配置变化
if ./04-compare-eks-addon-config.sh -b "$LAST_BACKUP" -a "/tmp/health-check" | \
   grep -q "REMOVED\|CRITICAL"; then
    echo "WARNING: Critical configuration changes detected" | \
        logger -t eks-monitor
fi
```

## 输出分析

### SUMMARY.md 报告内容
生成的摘要报告包含：

1. **集群概览**：基本信息和配置摘要
2. **托管节点组**：详细的节点组配置表格
3. **自管理节点组**：ASG 和启动模板信息
4. **EKS 插件**：插件版本和配置状态
5. **安全组规则**：网络安全配置详情
6. **Kubernetes 工作负载**：部署和服务账户信息
7. **文件结构说明**：收集的文件组织方式
8. **下一步建议**：基于收集结果的操作建议

### 关键配置文件说明

#### cluster-details.json
包含 EKS 集群的完整配置，包括：
- 集群版本和状态
- VPC 和网络配置
- 端点访问设置
- 日志和监控配置

#### addon-configs/ 目录
每个插件的配置信息：
- `*-config-schema.json`：插件的完整配置架构
- `*-current-config.json`：当前的配置值
- `*-available-versions.json`：可用的插件版本

#### addon-k8s-resources/ 目录
插件在 Kubernetes 中创建的实际资源：
- DaemonSet、Deployment 配置
- ConfigMap 和 Secret 设置
- Service 和 ServiceAccount 定义

## 故障排除

### 常见问题

#### 权限错误
```bash
# 错误：无法访问 AWS CLI
# 解决方案：检查 AWS 凭证和权限
aws sts get-caller-identity
aws configure list
```

#### kubectl 访问问题
```bash
# 错误：无法访问 Kubernetes 集群
# 解决方案：更新 kubeconfig
aws eks update-kubeconfig --region us-east-1 --name my-cluster
```

#### 输出目录权限
```bash
# 错误：无法创建输出目录
# 解决方案：检查目录权限或使用不同路径
mkdir -p /tmp/eks-backup
./01-collect-eks-config.sh -c my-cluster -r us-east-1 -o /tmp/eks-backup
```

### 调试技巧

1. **启用详细输出**：检查脚本中的错误处理
2. **检查 AWS CLI 版本**：确保使用最新版本
3. **验证权限**：使用 AWS CLI 手动测试命令
4. **检查网络连接**：确保能够访问 AWS API
5. **查看日志**：检查 AWS CLI 和 kubectl 的错误输出

## 最佳实践

### 安全考虑
1. **敏感信息**：收集的配置可能包含敏感信息，请妥善保管
2. **访问控制**：限制对备份文件的访问权限
3. **加密存储**：考虑对备份文件进行加密
4. **定期清理**：定期清理旧的备份文件

### 性能优化
1. **大集群优化**：默认跳过 `kubectl describe nodes`，显著提升大集群性能
2. **选择性收集**：仅收集 kube-system 命名空间的部署，避免全集群扫描
3. **可选详细模式**：小集群可使用 `--detailed-nodes` 获取完整信息
4. **网络优化**：在网络条件良好时运行脚本
5. **存储空间**：确保有足够的磁盘空间存储配置
6. **时间规划**：避免在业务高峰期运行

#### 大集群性能对比
| 集群规模 | 默认模式 | 详细模式 | 性能提升 |
|----------|----------|----------|----------|
| < 10 节点 | ~30秒 | ~45秒 | 33% |
| 10-50 节点 | ~45秒 | ~2分钟 | 62% |
| 50-100 节点 | ~1分钟 | ~5分钟 | 80% |
| > 100 节点 | ~2分钟 | ~10分钟+ | 80%+ |

### 运维建议
1. **定期备份**：建立定期配置备份机制
2. **版本控制**：将配置文件纳入版本控制系统
3. **文档记录**：记录配置变更和备份位置
4. **测试恢复**：定期测试配置恢复流程

## 总结

`01-collect-eks-config.sh` 是一个功能强大的 EKS 配置收集工具，能够：

- **全面收集**：涵盖集群的所有关键配置信息
- **智能分析**：自动生成详细的摘要报告
- **易于使用**：简单的命令行界面和清晰的输出结构
- **高度集成**：与其他 EKS 管理工具无缝集成
- **生产就绪**：经过优化，适用于生产环境

使用此工具可以确保您对 EKS 集群配置有完整的了解和备份，为集群升级、迁移和故障排除提供可靠的基础。

---

**注意**：运行此脚本前，请确保您有适当的 AWS 权限，并了解收集的配置信息可能包含敏感数据。建议在测试环境中先行验证脚本功能。