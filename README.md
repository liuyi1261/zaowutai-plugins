# 造物台 Creation Studio · 插件市场（公开）

这是造物台「设置 → 插件」页读取的公开静态索引仓库，只放插件索引、说明和插件包；
**不放密钥、客户项目、授权数据、模型或安装包**。

- 索引：`index.json`
- 插件包：`plugins/*.zip`
- **当前暂无已上架插件**：验收用的示例包已撤回，`plugins` 为空；上架真实插件后会在这里和 `index.json` 列出。
- 当前第一版只支持**内容插件（技能包）**：`plugin.json` + `skills/*.md`，纯数据、不执行代码。
- 读屏/键鼠等工具插件以后另走独立进程协议，不放进这一版。

## 插件包格式

```text
plugin.json
README.md
LICENSE
skills/某个技能.md
```

`plugin.json` 字段示例：

```json
{
  "schema": 1,
  "id": "your.plugin",
  "name": "你的插件名称",
  "version": "0.1.0",
  "kind": "content",
  "permissions": ["skills"],
  "author": "造物台",
  "license": "MIT",
  "description": "……",
  "homepage": "https://github.com/liuyi1261/zaowutai-plugins"
}
```

规则：`id` 小写字母开头，只能含小写字母/数字/`._-`；`version` 版本号；`kind` 第一版只能是 `content`；
`permissions` 只能是 `["skills"]`；`license` 必填（如 MIT）。技能文件放 `skills/*.md`，
frontmatter 写 `name` / `description` / `whenToUse`。插件压缩包最多 5MB、最多 40 个技能。

## 许可

`index.json` 采用 MIT 许可；第三方插件必须在各自 `plugin.json`
和插件包内写清许可与版权声明。使用第三方开源代码改造时，请同时保留其原始版权与许可文本。
