# proxy-rules

维护分流规则，同时提供 **Bowel 原生分组包 / 服务包**（`packs/`）和 **mihomo / Clash Meta 通用规则集**（`rules/`）。不包含节点信息或订阅地址。

## 目录结构

- `packs/download/pack.yaml`：Bowel「下载」分组包（GitHub 发行版下载 + 海外主流云盘）
- `packs/daily/pack.yaml`：Bowel「日常」分组包（X / Twitter、GitHub、Google）
- `packs/personal-direct/pack.yaml`：Bowel「个人直连」服务包（个人补充自用直连域名，导入后自动归入「直连」组）
- `rules/download.yaml`：「下载」通用规则集（`behavior: classical`，`format: yaml`）
- `rules/daily.yaml`：「日常」通用规则集（`behavior: classical`，`format: yaml`）
- `rules/direct.yaml`：「个人直连」通用规则集（`behavior: classical`，`format: yaml`）

## Bowel 导入方式

### 1. 导入分组包 / 服务包（推荐）

打开 Bowel → **路由组** → **导入服务包** → **从链接**，分别复制以下链接导入：

**下载分组包**

```text
https://raw.githubusercontent.com/liao666brant/proxy-rules/main/packs/download/pack.yaml
```

**日常分组包**

```text
https://raw.githubusercontent.com/liao666brant/proxy-rules/main/packs/daily/pack.yaml
```

**个人直连服务包**（自动归入内置「直连」组）

```text
https://raw.githubusercontent.com/liao666brant/proxy-rules/main/packs/personal-direct/pack.yaml
```

推荐分组顺序（自上而下匹配）：

`拦截 → AI 服务 → 流媒体 → 下载 → 日常 → 开发 → 直连 → 其他流量`

说明：

- 「下载」必须排在「日常」和「开发」之前，避免下载域名被宽泛的 `geosite:github` / `geosite:google` 截流。
- 「日常」必须排在「AI 服务」和「流媒体」之后，避免 `geosite:google` / `geosite:github` 截流 Gemini、GitHub Copilot 与 YouTube。
- 导入后可将「下载」组策略设为按下载速度自动选路（`auto` / `by: download`）。

### 2. 导入规则集

也可在 Bowel 中直接复制以下链接导入通用规则集：

**下载规则集**

```text
https://raw.githubusercontent.com/liao666brant/proxy-rules/main/rules/download.yaml
```

**日常规则集**

```text
https://raw.githubusercontent.com/liao666brant/proxy-rules/main/rules/daily.yaml
```

**个人直连规则集**（导入后指向「直连」组）

```text
https://raw.githubusercontent.com/liao666brant/proxy-rules/main/rules/direct.yaml
```

## mihomo / Clash Meta 配置示例

```yaml
rule-providers:
  download:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/liao666brant/proxy-rules/main/rules/download.yaml
    path: ./ruleset/download.yaml
    interval: 86400

  daily:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/liao666brant/proxy-rules/main/rules/daily.yaml
    path: ./ruleset/daily.yaml
    interval: 86400

  personal-direct:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/liao666brant/proxy-rules/main/rules/direct.yaml
    path: ./ruleset/direct.yaml
    interval: 86400

rules:
  - RULE-SET,download,下载
  - RULE-SET,daily,日常
  - RULE-SET,personal-direct,DIRECT
```

## 维护说明

- 修改规则时同步更新 `rules/*.yaml` 和 `packs/*/pack.yaml`。
- Bowel 分组包仅在 `version` 递增时触发已安装客户端更新，修改 `packs/*/pack.yaml` 后需同步提升语义化版本号。
- 仓库内 `GeoSite` 依赖 `MetaCubeX/meta-rules-dat`；「日常」中的 GitHub 规则采用显式域名后缀，避免 `GEOSITE,github` 将 `npmjs.org`、`npmjs.com`、`ghcr.io` 从「开发」组截走。
