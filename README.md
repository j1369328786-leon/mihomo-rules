# mihomo-rules
mihomo / Nikki 用的远程 rule-provider 规则集（fake-ip 真实解析例外等），供 raw.githubusercontent.com 直接引用

## 文件清单

| 文件 | 用途 | behavior |
|---|---|---|
| `fakeip-exceptions.yaml` | fake-ip 真实解析例外：这些域名必须拿到真实 IP（NTP / STUN / DDNS / 微软登录 / 探测域等） | domain |
| `chinaip.yaml` | 国内直连 IP 总表：国内公共 DNS 的 DoH 域名 + 国内 IP 段，5431 条 | classical |

引用方式（以 chinaip.yaml 为例，组名换成你自己的）：

```yaml
rule-providers:
  ChinaIP:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/j1369328786-leon/mihomo-rules/main/chinaip.yaml
    path: ./ruleset/chinaip.yaml
    interval: 86400
rules:
  - RULE-SET,ChinaIP,DIRECT,no-resolve
```
