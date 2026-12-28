<img src="assets/readme/hero.svg" width="100%" alt="zlib-upload-metadata：用 AI Agent 和浏览器自动化批量补全 Z-Library 上传元数据">

<p align="center">
  <img src="https://img.shields.io/badge/%E7%B1%BB%E5%9E%8B-Agent%20Skill-0e7490?style=flat&labelColor=454545" alt="类型: Agent Skill"> <img src="https://img.shields.io/badge/%E6%B5%8F%E8%A7%88%E5%99%A8%E9%A9%B1%E5%8A%A8-bsk%20CLI%200.6.0-c2410c?style=flat&labelColor=454545" alt="浏览器驱动: bsk CLI 0.6.0"> <img src="https://img.shields.io/badge/%E5%8D%8F%E8%AE%AE%E7%89%88%E6%9C%AC-protocol%202.0-0e7490?style=flat&labelColor=454545" alt="协议版本: protocol 2.0">
  <br>
  <img src="https://img.shields.io/badge/%E6%94%AF%E6%8C%81%E6%B5%8F%E8%A7%88%E5%99%A8-Edge%20%7C%20Chrome-1d4ed8?style=flat&labelColor=454545" alt="支持浏览器: Edge | Chrome"> <img src="https://img.shields.io/badge/%E5%85%83%E6%95%B0%E6%8D%AE%E6%9D%A5%E6%BA%90-EPUB%20OPF%20%7C%20PDF%20%C2%B7%20OPAC-0e7490?style=flat&labelColor=454545" alt="元数据来源: EPUB OPF | PDF · OPAC"> <a href="https://github.com/Haoo-7/zlib-upload-metadata/blob/main/LICENSE"><img src="https://img.shields.io/badge/MIT-a16207?style=flat" alt="MIT"></a>
</p>

zlib-upload-metadata 是一个 Agent Skill：让 AI Agent 通过 bsk CLI 驱动你已登录的浏览器，批量补全 Z-Library 上传队列的书目元数据。
它替你读取真实书目、填写并回读校验字段；发布始终由你人工确认。

## 为什么需要它

- **手工 24 本**：每本 4–6 分钟，光查资料、填字段、回读就要两个多小时，大半时间花在切窗口和复制 ISBN 上。
- **脚本批处理**：实测 **23 本约 17 分钟**，节奏是「打开 → 等 7 秒 → 同一填表脚本执行 3 次 → 保存 → 等 3 秒」。

## 它能做什么

- 批量处理 `Fill out info` / `Ready to publish` 条目，覆盖书名、作者、分类、语言、出版社、丛书、年份、页数、简介和 ISBN。
- 读取 EPUB 内嵌 OPF 获取真实书目，PDF 再检索图书馆 OPAC 补全出版信息。
- 写入分类与语言的底层字段，并调用 Trumbowyg API 填写简介，避开不稳定的多层 UI。
- 提取 PDF 首页作为封面，或上传本地图片补封面，找不到时明确留缺。
- 回读书目、分类、简介、语言与封面状态，保存后重新打开条目验证。
- 记录每本书的 ISBN、分类与保存结果，最后统一汇总，把 Publish 留给你。

<img src="assets/readme/concept.png" width="72%" alt="书堆被扫描线读取，信息流入结构化表单" style="display:block;margin:24px auto">

<img src="assets/readme/section-setup.svg" width="100%" alt="安装">

## 安装

**交给 Agent**：把这个仓库地址丢给它，说「装这个 skill」即可。

```bash
npx skills add Haoo-7/zlib-upload-metadata
```

或者直接 clone 到你的 skills 目录（各宿主的放置路径不同，按你所用的 Agent 文档来）：

```bash
git clone https://github.com/Haoo-7/zlib-upload-metadata
```

**运行时依赖**：[Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) 提供的 `bsk` CLI 与浏览器扩展。

1. 安装 bsk CLI，并确认 **CLI / daemon 为 0.6.0**。
2. 从 [Tencent/BrowserSkill Releases](https://github.com/Tencent/BrowserSkill/releases) 下载 `ext-v0.6.0` 对应的 `browser-skill-extension-v0.6.0-chrome.zip`，解压到本地固定目录。
3. 在 Edge 打开 `edge://extensions/`，开启「开发人员模式」并选择「加载解压缩的扩展」；停用旧扩展，在新扩展中确认端口 `52800` 并保存配对。

**版本必须对齐：CLI / daemon 0.6.0 + 扩展 0.6.0 = protocol 2.0。** 旧扩展 0.5.0 使用 protocol 1.9，错配时日志会报 `kicked: protocol major mismatch (peer=1.9, local=2.0)`，`bsk upload` 还可能报 `Not allowed` 或 `could not complete the native file drop: -32602 Not allowed`；正确做法是升级扩展，不是降级 CLI。更换 daemon 后还要点一下浏览器扩展图标重连，否则后续命令会报 `no browsers connected`。

## 用法

1. 找到浏览器实例并启动会话，输出最后一行的短串就是 session id，记为 `SID`：

   ```bash
   bsk browsers
   bsk session start --browser <id> --agent-name "WorkBuddy" --project "zlib" --no-focus
   ```

2. 进入上传集合页（不是会 404 的 `/uploader`）：

   ```bash
   bsk navigate --session "$SID" https://z-library.sk/uploader/collections
   ```

3. 让 Agent 按 `SKILL.md` 逐本处理：优先读取 EPUB 的 OPF，PDF 查图书馆 OPAC；每次浏览器动作前都重新同步，并把新的 `context_id` 与顶层 `observation_id` 传给后续命令：

   ```bash
   bsk cooperate sync --session "$SID" --json
   ```

4. 按「打开 → 7 秒 → 填 3 次 → 保存 → 3 秒」的节奏运行；保存后重开条目，重点回读 Category 和 Description，再记录处理日志。
5. 核对汇总并人工决定是否发布，然后结束会话：

   ```bash
   bsk session stop "$SID"
   ```

模板占位符中，`{{CONTRIBUTOR}}` 是整理者署名、`{{YOUR_ACCOUNT}}` 是账号展示名；按需替换。**标题署名是可选的**，格式由自己定（常见做法是 `书名 · 署名`），只在你明确要求时才加。

<img src="assets/readme/section-pitfalls.svg" width="100%" alt="它踩过的坑">

## 它踩过的坑

- **控制票据与弹窗时序失效**：共享页面控制使用一次性票据且弹窗打开后观察仍会变化，旧票据会报 `control context no longer belongs to the current document`，打开 3 秒就填也只有 20% 成功率；每个动作前重新 `cooperate sync`，改为等 7 秒并把同一段幂等填表脚本执行 3 次。
- **Category 看似选上却没存**：点分类名只会展开或折叠树，真正提交的是 `select[name="categories[]"]`；从 `li[data-id]` 读取分类 ID，创建并选中对应 option、触发 `change`，保存后重开核对按钮 label。
- **Description 显示 0/2000 或第二次写入被吞**：隐藏 textarea 与 Trumbowyg 内部状态并不同步；确认编辑器就绪后调用 `jQuery('#description').trumbowyg('html', ...)`，再回读 `innerText.length` 核对。
- **表单白填或重复提交**：Escape 会丢弃整个表单，Save 超时也不代表可以安全重放；用 Close / Discard 关弹窗，超时先 sync 查状态，保存后重开回读，绝不自动连点 Save。
- **封面“没有”与“抓不到”容易误判**：`Sorry, looks like the file cover isn't available` 是每个弹窗都有的占位模板，Fetch 对中文及港台旧书也常无结果；用 `input[name="coverUpd"][value="book"]` 检查封面，优先从 PDF 首页导出图片，再通过版本对齐后的 `bsk upload` 上传。

## 兼容与边界

- 只支持 **Z-Library 网页端**的 FTP Collections / My Uploads 上传队列，入口为 `https://z-library.sk/uploader/collections`。
- 通过 bsk 控制你已登录的浏览器，**不碰账号密码**；缺失的 ISBN 或页数留空，不凭印象编造。
- 保存可以自动化，**发布永远留给人工确认**；Agent 不自动点击 Publish，ISBN 与站内条目重复时可能被标为 `Duplicated`。

License: MIT