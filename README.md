# Mew 工具桥在线模板源（官方精选）

本仓库为 Mew 桌面端「应用中心 → 工具桥 → 模板市场 → 模板管理」提供可直接导入的在线模板包（JSON）。
全部模板不含任何密钥、请求头、环境变量或鉴权值；HTTP/脚本类模板在添加后可按需补充自己的配置。

## 模板源地址

| 模板源 | 数量 | 原始地址 |
| --- | --- | --- |
| Mew 官方 · 开发工具链 | 9 | `https://raw.githubusercontent.com/xcrcxzjjsq-dotcom/mew-bridge-templates/main/packs/dev-toolchain.json` |
| Mew 官方 · 系统与网络诊断 | 9 | `https://raw.githubusercontent.com/xcrcxzjjsq-dotcom/mew-bridge-templates/main/packs/system-diagnostics.json` |
| Mew 官方 · 公开 API 精选 | 13 | `https://raw.githubusercontent.com/xcrcxzjjsq-dotcom/mew-bridge-templates/main/packs/web-apis.json` |
| Mew 官方 · 文本与数据小工具 | 12 | `https://raw.githubusercontent.com/xcrcxzjjsq-dotcom/mew-bridge-templates/main/packs/text-automation.json` |

在 Mew 中打开：应用中心 → 工具桥 → 模板管理 → 粘贴上面的地址 → 添加模板源。

## 模板包格式

```json
{
  "version": 1,
  "kind": "mew-bridge-templates",
  "name": "模板源名称",
  "templates": [
    { "id": "唯一ID", "name": "名称", "description": "说明", "kind": "cli | http | script", "category": "dev | api",
      "requirement": "运行要求", "preview": "预览", "risk": "read | write | destructive", "cli": { "command": "...", "args": [] } }
  ]
}
```

- 单个模板源最多 50 个模板，响应大小上限 256 KB。
- 远程模板只允许白名单字段，不能携带密钥、请求头、环境变量与鉴权值。
- 更新模板：直接修改本仓库 `packs/` 下的文件并推送；用户在「模板管理」点击刷新即可获取新版本。

## 模板说明

- **开发工具链**：Git、pnpm、pip、Docker、Java、Go、Rust、.NET 版本与 Git 最近提交（需本机已安装对应命令）。
- **系统与网络诊断**：Windows 下的系统版本、CPU、内存、高占用进程、监听端口、Ping、DNS、ARP、路由表。
- **公开 API 精选**：全部免密钥，包括 IP 归属地、城市经纬度、实时天气、空气质量、汇率、法定节假日、npm/PyPI 包版本、GitHub 仓库信息、Hacker News 热榜。带 `{参数}` 的模板由模型按需填入参数。
- **文本与数据小工具**：JSON 美化/压缩、Base64/URL 编解码、文本统计、行去重排序、时间戳转换、敏感信息脱敏、CSV 转 JSON（通过 `input` 传入文本）。

## 许可

MIT
