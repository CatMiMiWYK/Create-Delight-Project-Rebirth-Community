# Create-Delight-Project-Rebirth-Community

齿轮盛宴（Create Delight Project Rebirth）社区版。本目录既是可被 PCL 直接打开运行的整合包实例，也是 packwiz 仓库：模组以 `mods/*.pw.toml` 描述，jar 本体不入库；配置、KubeJS 脚本、资源包与任务书随仓库维护。

目录结构与部署流程对齐上游 [Create-Delight-Project-Rebirth](https://github.com/Jasons-impart/Create-Delight-Project-Rebirth)。

| 我想做什么 | 从哪里开始 |
| --- | --- |
| 下载整合包游玩或开服 | [安装指南](docs/install/README.md) · [发布下载](https://github.com/CatMiMiWYK/Create-Delight-Project-Rebirth-Community/releases) |
| 从源码开发或测试 | [开发指南](docs/DevGuide.md) |
| 查看维护规范或历史记录 | [文档目录](docs/README.md) |

## 仓库说明

- 基线：Minecraft 1.21.1 / NeoForge 21.1.266
- `pack.toml` / `index.toml`：packwiz 包描述与文件索引
- `mods/*.pw.toml`：模组清单（不含 jar）
- `config/`、`defaultconfigs/`、`kubejs/`：整合包配置与脚本
- `resourcepacks/`、`tacz/`、`schematics/`：随包发布的资源与蓝图
- 运行时产物（存档、日志、缓存、启动器状态、jar 本体）已由 `.gitignore` 排除

```bash
packwiz install pack.toml
packwiz update --all
```

项目自有代码允许公开查看、学习、修改和非商业再分发。商业使用须事先取得书面授权。完整条款见 [LICENSE](LICENSE)。
