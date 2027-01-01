# 《蒸汽朋克研究：煤气灯下的选择》简体中文汉化项目

## 项目简介

本项目为 Hosted Games 发行的互动小说《[A Study in Steampunk: Choice by Gaslight](https://store.steampowered.com/app/421630/)》提供 Steam 版简体中文汉化补丁。

原作由 Heather Albano 创作，英文原文约 27.7 万词。游戏通过 ChoiceScript 处理剧情分支与数值判定。补丁涵盖正文、选项、游戏内成就和常用界面，并收录 71 则可在当前页面展开的译注。点击「注」即可查看，再点一次即可收起。

- **当前版本**　[v1.0 人工校对版](https://github.com/ZeratalSky/A-Study-in-Steampunk-CN-Patch/releases/latest)
- **翻译技术**　Gemini 3 + GPT 6.3 Astra + 人工翻译
- **项目状态**　人工校对持续进行中，欢迎参与。

## 参与校对与反馈

- **加入校对或反馈译文问题**　请加入 QQ 群 **1124796461**，或发邮件至 [wty13208@163.com](mailto:wty13208@163.com)。反馈译文时，请尽量附上相关原句或游戏截图。
- **报告补丁故障**　如遇卡死、黑屏或程序报错，请发邮件至 [zeratalsky@gmail.com](mailto:zeratalsky@gmail.com)，或在 GitHub [提交 Issue](https://github.com/ZeratalSky/A-Study-in-Steampunk-CN-Patch/issues/new)。请附上错误截图，并说明补丁版本及发生问题前的操作。

感谢 [ParaTranz 项目 20863](https://paratranz.cn/projects/20863) 的译者和校对者。协作译文采用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 许可，本项目据此修订译文并增补译注。

## 玩家安装说明

1. 从[最新发行版](https://github.com/ZeratalSky/A-Study-in-Steampunk-CN-Patch/releases/latest)下载 `app.asar`。本版可直接安装，无需先装旧版。
2. 完全退出游戏，备份存档。在 Steam 库中右键点击游戏，依次选择「管理」→「浏览本地文件」。
3. 打开 `resources` 文件夹，将原有的 `app.asar` 备份到游戏目录外。
4. 把下载的 `app.asar` 放入 `resources` 并替换原文件。保留同级的 `app.asar.unpacked` 文件夹，随后启动游戏。

如需还原，退出游戏后将备份的 `app.asar` 放回原处。

---

## 📂 仓库目录结构
```text
/Steampunk-Gaslight-CN
├── /tools                  # 汉化工具集
│   ├── convert.js          # 核心脚本：将翻译后的 .txt 同步至游戏读取的 .json 字典
│   ├── unpack.bat          # 一键解包工具：提取 app.asar 资源
│   ├── pack.bat            # 一键封包工具：封装修改后的资源，自动处理二进制依赖
│   └── convert_all.bat     # 批量处理脚本：一键同步所有场景文本与索引
├── /source_en              # 英文原版 .txt 剧情文件（校对基准）
├── /ai_cn                  # AI 校对阶段的 .txt 底稿
├── /manual_cn              # 人工精修版 .txt（人工汉化提交区）
├── /images_en              # 原版的图片资源（如标题图、章节题图等）
├── /images_cn              # 汉化后的图片资源（如标题图、章节题图等）
├── /ui_en                  # 原始 UI 文件 (HTML/CSS/JS)
├── /ui_cn                  # 汉化后的 UI 文件
├── GLOSSARY.md             # 汉化术语表（确保专有名词译名统一）
└── README.md               # 项目说明文档
```
---

## 🛠️ 技术指南与工作流
本项目基于 Electron 架构。游戏在运行时并不直接读取 .txt 文件，而是读取同名的 .txt.json 字典文件，因此文本修改后必须经过同步步骤。

### 1. 环境准备
使用本项目工具前，请确保系统中已安装 Node.js。

### 2. 解包资源 (Unpack)

1. **准备原始文件**：从正版游戏的安装目录（`resources` 文件夹）中，将以下两个内容一并放入本项目根目录：
   - **`app.asar`**：核心资源包。
   - **`app.asar.unpacked`** 文件夹：包含游戏运行所需的二进制依赖（如 `.node`, `.dll` 等文件）。
   
   > **注意**：这两个内容必须成对存在。若缺失 `.unpacked` 文件夹，会导致解包不完整或封包后的游戏无法正常启动。

2. **执行解包**：运行 `unpack.bat`，脚本会将资源解压至 `unpacked/` 文件夹。

### 3. 文本修改与资源替换逻辑

为了确保补丁的完整性，协作时请根据文件类型前往对应路径进行修改：

#### 📝 剧情文本 (Scenes)
- **存放路径**：`unpacked/deploy/scenes/`
- **修改准则**：
  - 请对照 `/source_en` 中的原文进行翻译。
  - **严禁修改**任何以 `*` 开头的指令行（如 `*if`, `*choice`, `*set`, `*label`）。
  - **缩进规范**：ChoiceScript 极其依赖缩进。请务必保持行首空格数量与原文件完全一致，否则会导致游戏报错。

#### 💻 UI 界面与系统脚本 (UI)
- **存放路径**：`unpacked/deploy/` 
- **核心文件**：重点关注 `index.html`, `ui.js`, `scene.js`, `mygame.js`, `util.js`。
- **修改准则**：
  - 仅限修改双引号内的文本字符串（如菜单标题、按钮标签）。
  - **禁止改动函数逻辑与变量名**，否则可能导致 UI 无法渲染或存档功能失效。
  - 确保文件保存编码为 **UTF-8 (无 BOM)**。

#### 🖼️ 图片资源 (Images)
- **存放路径**：位于 `unpacked/deploy/`目录下。
- **替换方法**：
  - 参考 `/images_en` 确认原图位置。
  - 将 `/images_cn` 中汉化好的图片（保持原文件名与格式）覆盖至 `unpacked` 对应的原始路径。
  - 建议保留原图的尺寸与分辨率，以防止 UI 布局错位。

### 4. 同步索引 (Convert) - 关键步骤
修改完 .txt 文本后，必须更新对应的 JSON 字典：
- 运行 convert_all.bat。
- 该工具会通过 convert.js 扫描文本中的 *label 标签位置并生成全小写索引，确保跳转逻辑正确。

### 5. 重新封包 (Pack)

1. **执行封包**：运行 `pack.bat`。
2. **自动化处理逻辑**：
   - **自动备份**：脚本会首先将现有的 `app.asar` 备份为 `app.asar.bak`，以防封包失败导致资源丢失。
   - **依赖分离**：脚本使用专业命令将 `.node`、`.dll`、`.lib` 等二进制文件排除在压缩包外，并自动更新/同步至 `app.asar.unpacked` 文件夹中。
3. **运行建议**：
   - 封包完成后，必须确保生成的 **`app.asar`** 与 **`app.asar.unpacked`** 文件夹同时被复制回游戏的安装目录。
   - 缺少其中任何一项均会导致游戏启动时弹出“File not found”错误或黑屏。

---

## 📜 剧情加载顺序说明
若需了解或修改章节跳转逻辑，请参考核心引导文件：
- **路径**：unpacked/assets/scenes/startup.txt
- **逻辑点**：在该文件中搜索 *scene_list 指令，其下方按顺序罗列的文件名即为游戏剧情的实际加载与衔接逻辑。

---

## 🤝 协作规范
1. **译名统一**：修改文本前请查阅 GLOSSARY.md。
2. **提交修改**：建议通过 Pull Request 提交润色后的 .txt 文件。
3. **Bug 反馈**：若遇到逻辑死循环或变量报错（如 expected 2 was 4），请提交 Issue 并附带报错截图。

---

## ⚠️ 免责声明
- 本补丁仅供翻译交流与技术学习使用，严禁用于任何形式的商业用途。
- 游戏本体版权归原作者 Heather Albano 及发行商 Hosted Games 所有。请支持正版作品。
