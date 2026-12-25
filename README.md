# 造物台 Creation Studio · 插件市场（公开）

这是造物台「设置 → 插件」页读取的公开静态索引仓库：只放插件索引和说明；
**不放密钥、客户项目、授权数据、模型或安装包**。插件包可以放在本仓库的 Release，也可以放在插件自己的 GitHub 仓库 Release（通过 `repo` 字段声明）。

- 索引：`index.json`
- 当前已上架：**OFM 接入（Our Free Model）** `liuyi1261.ofm`（服务插件，1.0.0）
  - 插件源码/说明：https://github.com/liuyi1261/zaowutai-plugin-ofm
  - 下载包：https://github.com/liuyi1261/zaowutai-plugin-ofm/releases/download/v1.0.0/zaowutai-plugin-ofm-1.0.0.zip
  - 它自带 OFM v3.2.6 standalone 服务与 Node + Bun 运行时（全新机器无需另装 Bun；zip 约 92.6MB），安装后自动启动、自动登记/切换 OFM 文本模型档并接管旧手动档；独立插件，非 OFM 官方发布。使用前请读插件 README 与许可证/第三方声明。

## 插件类型（插件宿主 v1）

- `kind: "content"`：内容插件（技能包，`plugin.json` + `skills/*.md`），纯数据不执行代码；权限只允许 `["skills"]`。
- `kind: "service"`：服务插件（`schema: 2`、`api: 1`、`permissions: ["service"]`）；插件自带 exe/cmd 本地服务，造物台负责安装、启动、健康检查、日志、停用/卸载。**服务程序以当前用户权限运行，不是沙箱**，只安装信任来源。
- 工具插件、界面插件暂未开放。

完整插件格式、manifest/service/contributions 字段与许可证要求见造物台主仓库 `说明\插件宿主规范_20261225.md`。

## 索引条目格式（`index.json`）

```json
{
  "schema": 1,
  "name": "造物台插件市场",
  "updated": "2026-12-25",
  "plugins": [
    {
      "id": "liuyi1261.ofm",
      "name": "OFM 接入（Our Free Model）",
      "version": "1.0.0",
      "kind": "service",
      "permissions": ["service"],
      "author": "liuyi1261（造物台作者；独立插件）",
      "license": "MIT + third-party (see plugin licenses)",
      "description": "自带 OFM 服务与 Node/Bun 运行时；安装后自动启动并登记/切换 OFM 文本模型档。",
      "repo": "liuyi1261/zaowutai-plugin-ofm",
      "download_url": "https://github.com/liuyi1261/zaowutai-plugin-ofm/releases/download/v1.0.0/zaowutai-plugin-ofm-1.0.0.zip",
      "sha256": "64位小写sha256"
    }
  ]
}
```

- 下载地址：旧内容插件可用本仓库 `releases/download/`、raw 或 jsDelivr；独立仓库插件写 `repo: "owner/repo"` 并让 `download_url` 以其 `https://github.com/<repo>/releases/download/` 开头。
- `sha256` 必填，安装前校验；zip 内 `id/version/kind` 必须与市场条目一致。
- 内容插件 zip ≤5MB；服务插件 zip ≤2GB。
- 第三方插件作者：请在你的插件仓库与插件包内写清来源、作者、许可证、第三方声明；基于 GPL/AGPL 等 copyleft 代码的衍生插件须按原许可开源/提供源码，不得只改作者名。

## 许可

`index.json` 与市场说明采用 MIT 许可；各插件按自己 `plugin.json` / 包内 LICENSE / 第三方声明执行。
