# Create-Delight-Project-Rebirth-Community

社区版整合包的 packwiz 化仓库，目录结构对齐上游
[Create-Delight-Project-Rebirth](https://github.com/Jasons-impart/Create-Delight-Project-Rebirth)。

## 内容

- `pack.toml` / `index.toml`：packwiz 包描述与文件索引
- `mods/*.pw.toml`：模组清单（**不含 jar 本体**）
- `config/`、`defaultconfigs/`：整合包配置
- `kubejs/`：KubeJS 脚本、数据包、资源与语言文件
- `resourcepacks/`、`tacz/`：随包发布的资源包与 TACZ 枪包
- `icon.png`：整合包图标

## 安装/更新

使用支持 packwiz 的启动器（Prism/HMCL 等）或 packwiz 命令：

```bash
packwiz install pack.toml
packwiz update --all
```

模组 jar 由 packwiz 按 `mods/*.pw.toml` 下载，仓库本身不保存 jar。

## 说明

- 基线：Minecraft 1.21.1 / NeoForge 21.1.266
- 未能在 Modrinth 按哈希反查到下载源的 jar，列在 `_unresolved/` 中，需要手工补 URL 或改用直链托管
- 运行时产物（存档、日志、缓存、启动器状态）已由 `.gitignore` 排除
