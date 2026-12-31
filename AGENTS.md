# 项目协作说明

## 项目概览

Rule Forge 将 `entities/` 中的 YAML 规则实体，按 `policies/` 中的策略编排，生成 Clash 配置和按分组拆分的 Loon 规则文件。仓库不提供代理节点；Clash 生成配置中的文件型 proxy provider 指向 `./sub.yaml`。

## 目录与入口

- `entities/`：按业务分类存放规则实体。`entities/demo.yaml` 仅作格式示例，生成时排除。
- `policies/groups.yaml`：Clash 的 `proxy-groups` 定义。
- `policies/rule.yaml`：实体或标签到分组的映射，以及最终的 `default` 分组。
- `scripts/generate_clash.py`：生成单个 Clash YAML 配置。
- `scripts/generate_loon.py`：为有规则的分组生成 `loon-<group>.txt`。
- `.github/workflows/build.yml`：推送 `v*.*.*` 标签时生成产物并上传到 GitHub Release。

## 修改规则时

- 新实体放入合适的 `entities/<分类>/` 目录，使用 `.yaml` 扩展名，并参考同类文件及 `entities/demo.yaml` 的结构。
- 实体支持 `name`、`domains`、`suffix-domains`、`keyword`、`ipv4s`、`ipv6s`、`geo-ips`、`tags`。规则字段和 `tags` 都应是 YAML 列表；域名、CIDR、GEOIP 等值按对应字段填写。
- 两个生成器将上述规则字段依次映射为 `DOMAIN`、`DOMAIN-SUFFIX`、`DOMAIN-KEYWORD`、`IP-CIDR`、`IP-CIDR6`、`GEOIP`；IP 规则附加 `no-resolve`。
- `policies/rule.yaml` **从上到下**处理。每个实体文件只分配给首次匹配的策略；改动策略顺序可能改变大量规则的归属。策略可用 `entities` 选择器或 `tags` 匹配。选择器相对于 `entities/`，支持单文件、目录和通配符；全量选择器是 `*`。编辑 YAML 时建议将 `*` 或 `ads/*` 等选择器加引号。
- 策略的 `group` 必须与 `policies/groups.yaml` 中的分组 `name` 完全一致。名为 `default` 的策略只用于 Clash 的末尾 `MATCH`；Loon 不为它生成规则文件。
- Clash 脚本中的基础设置和 proxy provider 是内置常量。修改相关行为时查看 `scripts/generate_clash.py`，不要假设存在旧版 `policies/config.yaml` 或代理配置文件。

## 生成与检查

在仓库根目录运行：

```bash
python3 scripts/generate_clash.py -o clash.generated.yaml
python3 scripts/generate_loon.py -o loon
```

脚本优先使用 PyYAML；未安装时通过系统 `ruby` 读取和写入 YAML。修改实体、策略或生成器后，运行两个命令并检查输出是否符合预期，尤其是策略归属、规则顺序及 Loon 文件名。仓库目前没有独立的自动化测试套件。生成文件是产物，应修改源 YAML 或脚本，而不是手工修改产物。Loon 脚本不会清理输出目录中的旧文件；检查完整结果时先使用空目录。
