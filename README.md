# gameGuide

游戏知识库合集，专为「**AI 辅助游玩**」设计：把这个仓库交给 AI（ChatGPT / Gemini / Claude 等），游玩时发**截图或文字**提问，AI 查索引、定位答案；查不到就**联网补充并回写知识库**。

A collection of game knowledge bases built for **AI-assisted play**. Load this repo into an AI tool (ChatGPT / Gemini / Claude), then ask for help with a **screenshot or text** while you play. The AI looks up the index, finds the answer, and — if it's missing — searches online and **writes the answer back into the knowledge base**.

---

## 给玩家 · For players (humans)

1. **Clone** 本仓库 / Clone this repo.
2. 把整个仓库（或某个游戏文件夹）**加载进你的 AI 工具** / Load the repo (or one game folder) into your AI tool:
   - **Claude** — 新建 Project，把文件夹加进去 / new Project, add the folder.
   - **ChatGPT** — 上传文件 / 用 Project / 连接 GitHub 仓库 / upload files, use a Project, or connect the repo.
   - **Gemini** — 上传文件 / 用 Gem / upload files or use a Gem.
3. 游玩时发**截图或文字**提问 / Ask with a **screenshot or text** while playing.
4. AI 会查对应游戏的索引并**一步步**回答 / The AI navigates that game's index and answers step by step.

> 💡 如果 AI 联网补充并改了知识库文件，**review 改动后再 `git push`**。
> If the AI searched online and edited files, **review the diff before `git push`**.

---

## 给 AI 的使用协议 · Protocol for the AI

当用户加载本仓库、就某个游戏求助时，请按以下步骤 / When a user loads this repo and asks about a game, follow these steps:

1. **定位游戏 / Identify the game** → 进入对应游戏文件夹（如 `缺氧/`）。
2. **先读该游戏的索引 / Read the game's index first** — `00_索引...md`：内含「症状 → 文件」路由、文件清单、术语表/速查表入口。It has a symptom→file router, the file list, and glossary/cheat-sheet pointers.
3. **定位答案 / Locate the answer** — 打开相关主题文件；**截图**就先用「术语表 中英对照」把画面里的名字对上号，再查数值。For screenshots, use the bilingual glossary to map on-screen names, then look up the topic file.
4. **分步回答 / Answer step by step** — 「为什么 + 现在做什么 + 怎么预防」。Why → do-now → prevent.
5. **库里没有答案、或明显过时时 / If the KB lacks the answer or it's outdated:**
   1. **联网搜索 / Search online** — **优先官方 Wiki**（如 `oxygennotincluded.wiki.gg`），再 Reddit / Steam 攻略。Official wiki first, then Reddit / Steam guides.
   2. **先把答案给用户 / Answer the user first.**
   3. **回写知识库 / Write it back** — 编辑对应主题文件；若新增主题/文件，**同步更新该游戏的 `00_索引`**（清单 + 路由）；补上「来源」与可信度标注。Edit the topic file; if you added a topic/file, **sync that game's `00_索引`**; add a Source + confidence tag.
   4. **提交改动 / Commit** — 人类负责 `git push`。The human runs `git push`.
6. **引用来源 + 标注可信度 / Cite sources and confidence**，沿用本库约定。

---

## 回写约定 · Update conventions（保持一致，避免乱）

- **语言 / Language** — 中文为主 + 游戏术语**中英双标** `中文（English）`，对齐玩家的游戏内 UI。Chinese prose + bilingual game terms.
- **数值可信度 / Confidence tags** — `✓核对`（多来源或已核对）vs `⚠️待核`（单一来源/存疑）；**现值优先查官方 Wiki**。Tag every number ✓ or ⚠️; prefer the official wiki for current values.
- **不要编造 / No fabrication** — 查不到就说查不到，别猜。If you can't verify it, say so.
- **索引同步 / Keep the index in sync** — 新增文件/主题必须更新该游戏的 `00_索引`。
- **每个文件留「来源」/ Keep a Sources note**，注明 DLC 范围与版本注意。Note DLC scope and version caveats.
- **小步提交 / Small commits** — 一次改动写清楚 commit message。

---

## 仓库结构 · Structure

每个游戏一个顶层文件夹 / one top-level folder per game.

| 文件夹 Folder | 游戏 Game | 入口 Entry |
|---|---|---|
| `缺氧/` | Oxygen Not Included（缺氧）| `缺氧/00_索引与使用说明.md` |
| `博德之门3/` | Baldur's Gate 3（博德之门3）| `博德之门3/00_索引与使用说明.md` |

---

## 新增一个游戏 · Add a game

在根目录新建以游戏名命名的文件夹，放入：知识库主题文件 + 一个 `00_索引` 入口 + 一个该游戏的 `README.md`；再到上面的结构表里登记。
Create a new top-level folder named after the game, add: the KB topic files + a `00_索引` entry + a game-level `README.md`; then list it in the table above.
