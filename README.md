# agent_extentions

zAgent 控制台企业市场仓库（测试用）。

- `zagent.market.json`：仓库清单，声明 `demo-plugin` 为 market 条目
- `demo-plugin/zgt-ext.toml`：`zagent-demo` 测试插件清单

控制台「市场 → 资源源」添加本仓库后扫描并发布，桌面端发现页即可看到「控制台测试插件」；下架后桌面端刷新发现页即消失。
