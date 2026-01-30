# NetRuleConfig

一个综合性的网络配置规则集合仓库，整合了 OpenClash、Rocket、Stash 等多个平台的配置文件与规则。

## 📂 项目结构

本项目包含以下主要模块：

### 1. [OpenClashRules](./OpenClashRules)

OpenClash 相关的配置文件和规则整理。

### 2. [RefuseAd](./RefuseAd)

广告过滤规则与 DNS 配置相关文件。包含：

- DNS 设置
- ADGuardHome 过滤器
- 广告拦截域名列表

### 3. [RocketRules](./RocketRules)

Rocket (Shadowrocket) 配置文件与脚本。

- `RocketRules.conf`: 主配置文件
- `Modules`: 模块化配置
- `Rules`: 分流规则
- `scripts`: 自动化脚本

### 4. [StashRules](./StashRules)

Stash 及其相关的配置文件。

- `Default.yaml`: 默认配置
- 域名规则文件 (`domain-*.txt`)

## 🛠 使用说明

- 各个子目录下可能有其单独的 `README.md`，请查阅具体目录以获取更详细的说明。
- 本仓库规则可能会定期更新，建议关注更新日志。

## ⚠️ 免责声明

本项目提供的所有配置文件和规则仅供学习与技术交流使用，请勿用于非法用途。
