# mihomo-rules

mihomo / Nikki 用的远程 rule-provider 规则集，可直接用 raw.githubusercontent.com 链接引用。

## 文件清单

| 文件 | 用途 | behavior |
|---|---|---|
| `cn-ip.yaml` | 国内 IP 与域名总表：文件开头 4 条是国内公共 DNS（3 个 DoH 域名 + 1 个解析 IP），其后国内 IP 段 5427 条，共 5431 条 | classical（format: text） |
| `direct.yaml` | 直连域名总表：微软 664 + 苹果 168 + iCloud 53 + 局域网设备域名 132 + Steam 国服 19 + 通用直连大表 108159，共 109195 条 | domain |
| `adblock.yaml` | 广告与恶意域名总表，298351 条域名后缀 | domain |
| `adblock-extra.yaml` | 广告关键词拦截，24 条 `DOMAIN-KEYWORD`（按 substring 命中，如 admarvel / appsflyer / guanggao） | classical |
| `custom.yaml` | 自定义补充示例：2 条域名 + 2 条私网「回家」网段（4 条各自目标组不同，只作片段参考） | classical |
| `fakeip-exceptions.yaml` | fake-ip 真实解析例外：这些域名必须拿到真实 IP（NTP / STUN / DDNS / 微软登录 / 探测域等） | domain |

规则集都按来源分段，文件内每段都有中文注释说明这段是什么、多少条、从哪来。

## 引用方式

`cn-ip.yaml`（classical，text 格式，必须带 `no-resolve`）：

```yaml
rule-providers:
  CN-IP:
    type: http
    behavior: classical
    format: text
    url: https://raw.githubusercontent.com/j1369328786-leon/mihomo-rules/main/cn-ip.yaml
    path: ./ruleset/cn-ip.yaml
    interval: 86400
rules:
  - RULE-SET,CN-IP,DIRECT,no-resolve
```

`direct.yaml`（domain）：

```yaml
rule-providers:
  Direct:
    type: http
    behavior: domain
    format: yaml
    url: https://raw.githubusercontent.com/j1369328786-leon/mihomo-rules/main/direct.yaml
    path: ./ruleset/direct.yaml
    interval: 86400
rules:
  - RULE-SET,Direct,DIRECT
```

`DIRECT` 换成你自己配置里的直连策略组名；`CN-IP`、`Direct` 是 provider 名，可自行改名，但 `rule-providers` 的键和 `rules` 里的 `RULE-SET` 名必须一致。


广告拦截要配两个集合：域名表 `adblock.yaml` + 关键词表 `adblock-extra.yaml`。两者都不能省——关键词是 substring 匹配，域名表表达不了（见下面"两个坑"第 1 条）。

```yaml
rule-providers:
  Adblock:
    type: http
    behavior: domain
    format: yaml
    url: https://raw.githubusercontent.com/j1369328786-leon/mihomo-rules/main/adblock.yaml
    path: ./ruleset/adblock.yaml
    interval: 86400
  AdblockExtra:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/j1369328786-leon/mihomo-rules/main/adblock-extra.yaml
    path: ./ruleset/adblock-extra.yaml
    interval: 86400
rules:
  - RULE-SET,Adblock,REJECT
  - RULE-SET,AdblockExtra,REJECT
```

## 顺序建议

- 广告拦截类规则集要排在直连规则集**之前**，否则广告域会先被直连大表命中，拦截形同虚设。
- `cn-ip.yaml` 带 `no-resolve` 放前面没问题，IP 段不参与域名匹配。
- `direct.yaml` 是 10 万条量级的 domain 集合，整块放在直连区即可，不用逐条拆开。

## 两个坑

1. **`direct.yaml` 里没有 DOMAIN-KEYWORD / PROCESS-NAME**。`behavior: domain` 只装域名。微软那套常见的 4 个关键字（microsoft / 1drv / onedrive / skydrive）和 2 个进程名（OneDrive / OneDriveUpdater）装不进去，但这些主机都已被文件内的域名条目覆盖，一般不必另补；确实需要就写进 `rules` 或另建一个 classical 集合。同理，`IP-CIDR` 也放不进 `direct.yaml`，国内 IP 段在 `cn-ip.yaml`。
   这一点用 `mihomo convert-ruleset` 往返验证过：`behavior: domain` 的 yaml payload 里写 `DOMAIN-KEYWORD,xxx` 会被当成一个叫 `domain-keyword,xxx` 的垃圾域名，不报错但永远不命中，所以关键词必须单独用 classical 集合。
2. **fake-ip 与真实解析的取舍**见 `fakeip-exceptions.yaml` 头部说明：开 fake-ip 时命中 `direct.yaml` 的域名通常不会走真实 DNS，需要真实 IP 的链路要把域名加进 exceptions。
