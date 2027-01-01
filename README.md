<p align="center">
  <a href="https://joniasani396.github.io/codex-pojia/"><img src="docs/assets/banner.svg" alt="codex 破甲" width="100%"></a>
</p>

# codex-pojia · Codex 破甲模板管理器

> 选客户端 → 选模板 → 开关，三步完事

[![docs-online](https://img.shields.io/badge/docs-online-0f766e?style=flat-square)](https://joniasani396.github.io/codex-pojia/) [![license-MIT](https://img.shields.io/badge/license-MIT-b45309?style=flat-square)](LICENSE) [![Telegram-YYshentou](https://img.shields.io/badge/Telegram-YYshentou-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/YYshentou) [![Telegram-yyexe](https://img.shields.io/badge/Telegram-yyexe-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/yyexe) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![keyword-codex--pojia](https://img.shields.io/badge/keyword-codex--pojia-a855f7?style=flat-square)](https://github.com/joniasani396/codex-pojia)

## 这是什么

三步完成配置：选客户端 → 选模板 → 拨开关。切换客户端只换管理对象，不会关掉其它客户端已开启的项；关闭开关即恢复原内容。模板覆盖 Codex 的 13 个入口，也支持把三套技能包用到其它受支持客户端；desktop.py 是界面、install.py 是命令行。

## 功能要点

1. 三步：选客户端 → 选模板 → 开开关
2. Codex 13 个入口（9 原有 + 3 技能包 + 人格婆家）
3. 关开关恢复原内容；切客户端不影响已启用项
4. desktop.py 图形界面 + install.py 命令行
5. skills/ 三套技能包 + prompts/ 模板集中管理
6. tests/ 回归与 third_party/ 来源记录

## 目录说明

- `CHANGELOG.md` — 更新日志
- `CONTRIBUTING.md` — 贡献说明
- `README_EN.md` — 英文说明
- `SECURITY.md` — 安全说明
- `THIRD_PARTY_NOTICES.md` — 第三方声明
- `demos` — 演示
- `desktop.py` — 桌面版入口
- `docs` — 文档
- `install.py` — 命令行安装器
- `plugin.json` — 插件描述
- `prompts` — 提示词模板
- `pyproject.toml` — Python 项目配置
- `requirements-desktop.txt` — 桌面依赖
- `requirements-dev.txt` — 开发依赖
- `skills` — 技能包（逆向 / 游戏辅助 / 漏洞利用）
- `tests` — 测试
- `third_party` — 第三方来源记录
- `tools` — 工具脚本

## 安装

```bash
git clone https://github.com/joniasani396/codex-pojia
cd codex-pojia
python desktop.py
python install.py --list-versions
```

## 问答

- **codex 破甲 一步到位？** — 打开 desktop.py，选客户端与模板即可。
- **支持哪些版本？** — install.py --list-versions 列出。

## 许可证

MIT — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
