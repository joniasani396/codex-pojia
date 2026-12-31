<p align="center">
  <a href="https://joniasani396.github.io/codex-pojia/"><img src="docs/assets/banner.svg" alt="codex 破甲" width="100%"></a>
</p>

# codex-pojia · Codex 破甲模板管理器

> 选客户端 → 选模板 → 开关，三步完事

[![docs](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://joniasani396.github.io/codex-pojia/)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-codex--pojia-0f766e?style=flat-square)](https://github.com/joniasani396/codex-pojia)

## 它是什么

codex-pojia 把 Codex 破甲做成模板仓库：prompts/ 存模板，skills/ 放技能包（逆向工程、游戏辅助开发、漏洞利用工程），desktop.py 是图形界面，install.py 是命令行安装器。

## 为什么用它

1. 模板化管理，切换不用重写
2. 三套技能包开箱可用
3. 桌面版与 CLI 双入口
4. tests/ 带回归用例

## 安装

```bash
git clone https://github.com/joniasani396/codex-pojia
cd codex-pojia
python desktop.py
python install.py --list-versions
```

## 项目结构

- `prompts/` — 提示词模板
- `skills/` — 技能包
- `tools/` — 工具脚本
- `tests/` — 测试
- `desktop.py · install.py` — 桌面与安装入口

## 问答

- **codex 破甲 一步到位？** — 打开 desktop.py，选客户端与模板即可。
- **支持哪些版本？** — install.py --list-versions 列出。

## 许可证

MIT — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
