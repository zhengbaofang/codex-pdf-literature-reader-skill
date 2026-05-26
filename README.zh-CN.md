# Codex PDF 文献阅读 Skill

**语言：** [English](README.md) | 简体中文

这是一个可复用的 Codex skill，用于高准确率阅读学术 PDF、对比论文，并生成 Markdown/Obsidian 文献笔记。

它适合公式、表格、图片、算法、附录和实现细节都很重要的论文阅读任务。这个 skill 会要求 Codex 优先使用 OpenDataLoader PDF，进行二次核查，报告解析损坏区域，并保留不确定性日志，而不是把 PDF 解析问题隐藏掉。

## 安装

克隆本仓库，然后把 skill 文件夹复制到你的 Codex skills 目录。

PowerShell：

```powershell
git clone https://github.com/zhengbaofang/codex-pdf-literature-reader-skill.git
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.codex\skills" | Out-Null
Copy-Item -Recurse -Force ".\codex-pdf-literature-reader-skill\skills\pdf-literature-reader" "$env:USERPROFILE\.codex\skills\pdf-literature-reader"
```

macOS/Linux：

```bash
git clone https://github.com/zhengbaofang/codex-pdf-literature-reader-skill.git
mkdir -p ~/.codex/skills
cp -R codex-pdf-literature-reader-skill/skills/pdf-literature-reader ~/.codex/skills/
```

安装后重启 Codex，让 skill 出现在可用 skills 列表中。

## 解析器设置

这个 skill 会先检测是否可用 OpenDataLoader PDF。如果没有安装，在当前会话允许安装依赖或你批准安装的情况下，Codex 应先安装它，再开始阅读论文。

检测：

```bash
opendataloader-pdf --help
python -m pip show opendataloader-pdf
java -version
```

安装：

```bash
python -m pip install opendataloader-pdf
opendataloader-pdf --help
```

OpenDataLoader PDF 可能需要 Java 11 或更新版本。如果你使用 Anaconda，也可以把它安装到 conda 环境中；skill 会尝试 `opendataloader-pdf` 和 `conda run -n base opendataloader-pdf`。

## 示例提示词

```text
请仔细阅读这个文件夹中的 PDF。提取公式、算法、表格、图片和实现细节，并把经过核查的 Obsidian 笔记保存到 F:\obsidian-vault\01-文献调研。
```

```text
比较这三篇论文。保留符号差异、收敛性声明、限制条件和伪代码。每读完一篇论文都告诉我解析是否有损坏。
```

```text
请把你生成的 Markdown 笔记与原始 PDF 对照审查。检查公式、图片覆盖、缺失附录和不确定的解析输出。
```

更多例子见 [examples/example-prompts.md](examples/example-prompts.md)。

## 这个 Skill 会强制执行什么

- 阅读前先检测 OpenDataLoader PDF。
- 缺失时，在允许安装的情况下先安装 OpenDataLoader PDF。
- 优先用 OpenDataLoader PDF 解析，再考虑 fallback parser。
- 如果解析进程卡住，及时终止并报告。
- 每篇论文至少读两遍后再综合。
- 保留公式、算法流程、表格、图片、假设、限制条件和失败案例。
- 区分论文证明的结论和经验性观察。
- 对解析损坏或公式不明确的地方保留不确定性日志。
- 最终交付前验证 Markdown 和 Obsidian 图片链接。

## 许可证

MIT
