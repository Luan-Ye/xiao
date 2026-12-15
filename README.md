# xiao.yaml

由 GitHub Actions 自动聚合多个订阅节点生成的 Mihomo（Clash Meta）订阅配置。

## 订阅地址

- Raw: https://raw.githubusercontent.com/Luan-Ye/xiao.yaml/main/xiao.yaml
- ghfast.top（拉取最新）: https://ghfast.top/https://raw.githubusercontent.com/Luan-Ye/xiao.yaml/main/xiao.yaml
- jsDelivr (Fastly): https://fastly.jsdelivr.net/gh/Luan-Ye/xiao.yaml@main/xiao.yaml
- jsDelivr (Gcore): https://gcore.jsdelivr.net/gh/Luan-Ye/xiao.yaml@main/xiao.yaml

> jsDelivr 有缓存；需要立即获取最新内容时请使用 Raw 或 ghfast.top。

## 输出说明

- `proxies`：`SUBSCRIPTION_URLS` 中所有订阅的节点，经原配置的 Luanye 名称过滤规则过滤并去重后合并。
- `proxy-groups`：提供 `PROXY` / `AUTO` / `FALLBACK` 三个基础策略组。
- `rules`：本机/局域网地址直连，其余流量走 `PROXY`。
- 文件可直接作为 Mihomo 订阅导入；也可作为 `proxy-providers` 的 URL 使用（Mihomo 只读取其中的 `proxies`）。

## 维护方式

1. 打开 GitHub 仓库 Settings → Secrets and variables → Actions。
2. 编辑 Secret `SUBSCRIPTION_URLS`：每行一个订阅链接，可随时增删。
3. GitHub Actions 每天自动运行一次，也可以在 Actions 页面手动执行 Run workflow。
4. 如需调整节点过滤规则、基础分组或规则，编辑 `scripts/update_subscription.py` 后提交，Actions 会重新生成 `xiao.yaml`。

仓库只保存自动生成的节点订阅，不包含个人完整配置（TUN、DNS、控制面板、认证等）。

仅供学习、研究与技术交流使用。
