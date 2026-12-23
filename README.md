# explain-html

一个 [Agent Skill](https://agentskills.io/)：让 AI 把「讲解」写成一个可以交互的单文件 HTML 页面，而不是终端里的一长段文字。用在分析一段代码的逻辑、讲清一个架构或流程、学一个概念的时候。

我在 Claude Code 上使用。格式遵循 Agent Skills 开放规范，其它支持这个规范的工具也能加载（没有逐个测试）。Skill 正文是中文。

> An Agent Skill that makes the agent deliver explanations as a single self-contained, interactive HTML page instead of a long reply in the terminal. Steps become a playable animation, formulas get sliders that recompute live, every conclusion cites a code location, and constants are checked against the source. The skill text is written in Chinese.

![TF-IDF 与 BM25 讲解页：拖动滑块，曲线和算式实时重算，旁边标出源码位置](assets/tfidf-bm25.png)

## 它解决什么问题

让 AI 讲解代码或概念，得到的通常是终端里的一长段文字。看完就滚走了，过几天找不到；公式和流程只能读，不能动手试；结论对不对，没有出处可查。

这个 skill 规定了讲解的输出形式：

- **写成单个自包含的 HTML 文件**（Tailwind CDN + 原生 JS，没有构建步骤），存到固定目录，并在目录页里加一行链接，以后能找回来。
- **用交互帮助理解**。流程做成可以逐步播放的动画，公式和阈值配上滑块实时重算，分支用开关模拟。
- **文字从严**。一句一事、主动语态、短句，同一个概念只用一个词，开头给术语表。写法参照简化技术英语（ASD-STE100）。
- **每个结论标出代码位置**。公式、常量、阈值必须从代码核对，不凭记忆写。
- **终端里只回文件路径和 3–5 条要点**，不重复页面内容。

Skill 全文不到 20 行：[skills/explain-html/SKILL.md](skills/explain-html/SKILL.md)。

## 示例

三个示例都是用这个 skill 生成的页面，原样放在 [examples/](examples/) 下。GitHub 不直接渲染 HTML，克隆后用浏览器打开。

| 示例 | 能动手试什么 | 讲的内容 |
|---|---|---|
| [tfidf-bm25.html](examples/tfidf-bm25.html) | 拖动 k1、b、文档长度、文档频率四个滑块，看曲线和算式怎么变；点公式里的变量，看它存在索引的哪里 | TF-IDF 与 BM25，公式和默认参数核对自 Lucene 和 rank_bm25 的源码 |
| [inverted-index.html](examples/inverted-index.html) | 改语料后逐步播放索引的构建过程；AND / OR 查询逐步合并倒排表 | 倒排索引 |
| [langgraph-terms.html](examples/langgraph-terms.html) | 搜索，按分类筛选 | LangGraph 核心术语，标出每个术语在源码里的位置 |

![倒排索引讲解页：逐步播放构建过程](assets/inverted-index.png)

![LangGraph 核心术语讲解页：可搜索、可筛选，每条带源码位置](assets/langgraph-terms.png)

## 安装

**Claude Code（插件）**

```
/plugin marketplace add shfscut/explain-html
/plugin install explain-html@explain-html
```

**其它工具，或者想直接改文件**

```bash
npx skills@latest add shfscut/explain-html
```

**手动**

```bash
git clone https://github.com/shfscut/explain-html.git
cp -r explain-html/skills/explain-html ~/.claude/skills/
```

## 使用

直接提讲解类的要求就会触发：

```
分析一下这个仓库里 BM25 打分的逻辑
讲解 LangGraph 的 checkpoint 是怎么工作的
帮我理解 OAuth 的授权码流程
```

页面默认存到 `~/claude-explain/<分类>/<主题>.html`，目录页是 `~/claude-explain/index.html`。想换目录，改 SKILL.md 的第 3 条。

不用于改代码、修 bug 和简短问答。

## 为什么这样设计

- **为什么是单文件 HTML**：不需要构建，也不需要起服务，双击就能打开，能长期保存，也能直接发给别人。
- **为什么要交互**：参数怎么影响结果、流程走到某一步时状态是什么，动手试一次比读几段文字清楚。
- **为什么限制写法**：读讲解的人正在学一个不熟的东西，长句和换着说的同义词都会增加负担。
- **为什么要标代码位置、核对常量**：模型凭记忆写的公式和默认值可能是错的，也可能已经过时。标出位置，读的人可以自己去核对。
- **为什么终端只回要点**：内容已经在页面里，再说一遍只是占上下文。

## 局限

- 页面用 Tailwind 的 CDN，离线打开时样式会丢。
- 存放目录写在 skill 正文里（`~/claude-explain/`），要换需要自己改。
- 讲解内容由模型生成。skill 要求从代码核对，但不能保证没有错。

## License

[MIT](LICENSE)
