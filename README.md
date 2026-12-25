# Loon 插件工作区

本仓库仅适配 **Loon 原生** 插件（`.lpx`）与 JavaScript 脚本 API。

## 目录结构

```text
.
├── .agents/skills/loon-plugin/   # 工作区 Skill、语法/API 速查与校验脚本
│   ├── SKILL.md
│   ├── references/
│   │   ├── plugin-syntax.md
│   │   └── script-api.md
│   └── scripts/
│       └── validate_lpx.py
├── plugins/                      # 正式 .lpx 插件文件
├── scripts/                      # 插件配套 .js 脚本
└── templates/                    # 通用插件与脚本模板
```

## 常用命令

校验 `.lpx` 插件文件：

```powershell
python .agents/skills/loon-plugin/scripts/validate_lpx.py plugins/your-plugin.lpx
```

## 导入到 Loon

发布 `.lpx` 到可访问的 URL 后，对 URL 进行编码并通过以下链接导入：

```text
loon://import?plugin=<URL编码后的插件地址>
```

或使用 Universal Link：

```text
https://www.nsloon.com/openloon/import?plugin=<URL编码后的插件地址>
```
