# Feishu/Lark to Obsidian

[English](#feishulark-to-obsidian) · [简体中文](#中文)

Export Feishu/Lark documents you are authorized to copy as Markdown and a plain-text comparison file. Use the browser extension for one open page or the Playwright CLI for a list of links.

## Browser extension

1. In Chrome or Edge, open `chrome://extensions` or `edge://extensions`.
2. Enable Developer mode, select **Load unpacked**, and choose the [browser-extension](browser-extension/) directory.
3. Open an authorized document or wiki page on a `*.feishu.cn` or `*.larksuite.com` host. Wait for the document to load and click the extension icon.
4. Check the browser's download folder for `Feishu Exports/<title>.md` and `<title>.raw.txt`. An `ERR` badge means the extension reported a problem. Hover over the icon for details. Even with an `OK` badge, check both files and compare them against the document.

See the [extension README](browser-extension/README.md) for the installation and badge details. The extension uses Manifest V3 and browser downloads, independently of the Node CLI.

## Batch CLI

Run from the repository root using Node.js and npm:

```bash
npm ci
cp -n links.example.txt links.txt
npm run export -- --check
```

This is a preflight, not an export. It loads Node dependencies, creates local directories, and reads nonblank, non-comment lines from `links.txt`, removing duplicates. It does not launch a browser, validate URLs, permissions, or the browser installation, or write Markdown. The [example list](links.example.txt) contains placeholders for the preflight only.

For a real export, put one authorized Feishu/Lark URL on each line of `links.txt`. Run `npm run install:browser` to install the Playwright Chromium build, then run `npm run export`. The CLI opens a separate Chromium window with a persistent profile in `browser-profile/`. Sign in there if needed, then return to the terminal and press Enter. Do not copy the profile or session data to another machine or include it in a bug report.

The CLI writes numbered Markdown files in `output/markdown/`, text backups in `output/raw-text/`, and per-document metadata in `output/meta/`. Check `output/manifest.json` for the outcome of every link. The command can complete even if individual links fail. Keep separate copies between runs if needed: the manifest and reused numbered filenames can be overwritten.

## Limits and local verification

- The tool does not grant access or permission to redistribute material. Export only documents you are authorized to copy. The Markdown and metadata can include document titles and source URLs. Read the files before moving them into an Obsidian vault, especially one that syncs.
- The CLI compares converted HTML with collected scroll text and prefers the longer Markdown body. The extension uses its own DOM extraction. Neither path is a complete archive of a live page. Collapsed content, uncommon layouts, embedded cards, Bitable, images, and attachments may be incomplete or missing. The raw-text file contains collected text and can contain page chrome or omit repeated lines. Compare important documents with the original.
- Run `node --check src/index.mjs` and `node --check browser-extension/background.js` for syntax, and use the sample-list preflight above for the CLI. These checks do not test real document extraction, browser permissions, or downloads.
- The macOS launchers [Check Environment.command](<Check Environment.command>) and [Run Export.command](<Run Export.command>) use the repository directory. A real-run launcher opens the Playwright browser, so use the check launcher for a preflight.

Implementation references: [Playwright](https://playwright.dev/), [Turndown](https://github.com/mixmark-io/turndown), and the [extension manifest](browser-extension/manifest.json).

<a id="中文"></a>

# 飞书 / Lark → Obsidian

把获得复制授权的飞书或 Lark 文档导出成 Markdown，并附一份纯文本供核对。单篇用浏览器扩展，批量链接用 Playwright 命令行工具。

## 浏览器扩展

1. 打开 Chrome 的 `chrome://extensions` 或 Edge 的 `edge://extensions`。
2. 开启开发者模式，点击「加载已解压的扩展程序」，选择 [browser-extension](browser-extension/) 目录。
3. 打开 `*.feishu.cn` 或 `*.larksuite.com` 下获授权的文档或知识库页面。等正文加载后点击扩展图标。
4. 在浏览器下载目录的 `Feishu Exports/` 下检查 `标题.md` 和 `标题.raw.txt`。如果角标显示 `ERR`，悬停查看错误。即使显示 `OK`，也要核对两个文件和原文。

扩展基于 Manifest V3，独立于 Node 命令行工具。详见[扩展说明](browser-extension/README.md)。

## 命令行批量导出

在仓库根目录运行以下命令。需要 Node.js 和 npm。

```bash
npm ci
cp -n links.example.txt links.txt
npm run export -- --check
```

`--check` 只加载依赖、创建本地目录、读取 `links.txt` 并去重，忽略空行和以 `#` 开头的行。它不开浏览器、不生成导出文件，也不验证网址、权限或浏览器安装。[示例列表](links.example.txt) 里的占位链接只用于检查流程。

正式导出时，把已获复制授权的飞书/Lark 链接填入 `links.txt`，每行一条。运行 `npm run install:browser` 安装 Playwright Chromium，再运行 `npm run export`。独立的 Chromium 窗口会把本地会话存入 `browser-profile/`。如需登录，在该窗口登录后回终端按回车。不要分享会话目录。

输出保存在仓库内。Markdown、纯文本和逐篇元数据分别写入 `output/markdown/`、`output/raw-text/`、`output/meta/`。命令整体执行结束不代表每条都成功，要读 `output/manifest.json` 的逐条结果。后续运行可能覆盖清单和重名的编号文件，需留存的批次请先另存。

## 限制与验证

- 能打开页面不等于有权复制或转发。导出物可能包含标题、来源地址和正文。放入 Obsidian 或开启同步前先检查，不要把真实文档、链接或会话发到公开 Issue。
- CLI 比较 HTML 转换结果和滚动累计文本，采用更长的 Markdown 正文。扩展采用自己的页面提取逻辑。两者都不能保证完整保留折叠内容、复杂卡片、多维表格、图片或附件。纯文本可能混入页面界面文字，也可能省去重复文本。重要文档请与原文核对。
- `node --check src/index.mjs` 和 `node --check browser-extension/background.js` 检查语法，上面的占位列表检查命令行流程。它们不验收真实页面、浏览器权限或下载。
- macOS 可用 [Check Environment.command](<Check Environment.command>) 进行预检。[Run Export.command](<Run Export.command>) 会实际启动浏览器。

## About / 关于

Maintained by [Tony Sheng (@shengdabai)](https://github.com/shengdabai). Related repositories: [browser-extensions](https://github.com/shengdabai/browser-extensions), [dev-guides-collection](https://github.com/shengdabai/dev-guides-collection), and [everything-claude-code](https://github.com/shengdabai/everything-claude-code).

See [SECURITY.md](SECURITY.md) for security reporting. Released under the [MIT License](LICENSE).
