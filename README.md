# Surge for Mac 分流配置

这是公开模板，不含可用的订阅或代理账号。请先在仓库外复制一份，再填写自己的参数。不要在 Git 跟踪的文件里填入真实凭据。

| 文件 | 用途 |
| --- | --- |
| [WgetCloud-Tailscale-Claude.conf](WgetCloud-Tailscale-Claude.conf) | 主配置：按进程和域名分流，支持链式代理、Tailscale 和 OpenTofu 下载直连 |
| [WgetCloud-Tailscale.conf](WgetCloud-Tailscale.conf) | 基础订阅规则 + Tailscale |
| [WgetCloud.conf](WgetCloud.conf) | 供两个配置引用的基础规则；所有订阅节点合并为一个示例节点 |
| [Default.conf](Default.conf) | 最简默认配置 |

## 使用

1. 把所选配置和 `WgetCloud.conf` 放在同一个 Surge 配置目录下。可以用自己的本地订阅替换后者，保留文件名。
2. 搜索 `<`，替换所有占位符（含尖括号）。不用的自定义规则可以整行删除。示例节点的 `NODE_*` 对应 Trojan 服务器、端口、密码和 TLS 服务名。
3. 主配置的 `SAIL_HOST`、`SAIL_PORT`、`SAIL_USERNAME`、`SAIL_PASSWORD` 对应小帆船 SOCKS5 出口。默认规则为 `FINAL,小帆船出口`，经「链式前置」连接；不用 SOCKS5 时请删除该节点并将 FINAL 改为可用策略。
4. `TAILSCALE_*` 分别填写本机名称、目标设备完整域名和 IP。按需替换或删除 `CUSTOM_DOMAIN_*`、`DIRECT_IP_*` 和 `COMPUTE_*` 规则。
5. 在 Surge 中验证配置后再启用。模板默认只监听本机，关闭局域网代理共享。

## OpenTofu

主配置在 GitHub 通用规则之前匹配：

```ini
AND,((PROCESS-NAME,tofu),(DOMAIN-SUFFIX,githubusercontent.com)),DIRECT
```

只让 tofu 访问该域名的请求直连，不改变其他进程的 GitHub 分流。直连不可用时，删除这条规则即可恢复后续策略。
