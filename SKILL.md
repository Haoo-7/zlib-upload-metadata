---
name: zlib-upload-metadata
description: 给 Z-Library 上传队列（FTP Collections / My Uploads）里的书批量补全元数据：书名、作者、分类、语言、出版社、丛书、年份、总页数、简介、ISBN，并可选给标题或简介加整理者署名（格式由用户定）。当用户说"填 z-library 上传信息/补充书目信息/把某本书的元数据填一下/上传队列填表"时使用；不要用于非 Z-Library 的上传站点、只查书目不写回页面的场景，或不涉及浏览器自动化的手工整理。
---

# Z-Library 上传元数据填写

把 Z-Library 上传队列里 `Fill out info` / `Ready to publish` 的条目补成完整书目信息。
底层用 `browser-skill`（bsk CLI）驱动用户已登录的浏览器，不碰账号密码。

## 0. 前置检查

```bash
bsk browsers                      # 拿到 edge/chrome 的 instance id
bsk session start --browser <id> --agent-name "WorkBuddy" --project "zlib" --no-focus
# 输出里最后一行的短串就是 session id，例如 stkk
```

**bsk 0.4.2 没有 `open` 子命令**，导航必须 `bsk navigate --session <sid> <url>`。

## 1. 每次操作都要重新 sync（最重要）

`bsk` 的共享页面控制是"一次性票据"：每个动作前都必须重新拿 `context_id` + **顶层** `observation_id`，否则报
`control context no longer belongs to the current document`。

在 bash 里封一个函数，后面所有动作都走它：

```bash
act() {
  local out cid oid
  out=$(bsk cooperate sync --session "$SID" --json 2>/dev/null)
  cid=$(echo "$out" | python -c "import sys,json;print(json.load(sys.stdin)['context_id'])")
  oid=$(echo "$out" | python -c "import sys,json;print(json.load(sys.stdin)['observation_id'])")
  bsk "$@" --session "$SID" --context "$cid" --observation "$oid" 2>&1 | grep -Ev "new bsk version|^$" | tail -3
}
```

`bsk evaluate` 也必须带 `--context` + `--observation`，否则直接报错。

## 2. 找到目标 collection

- 入口：`https://z-library.sk/uploader/collections`（**不是** `/uploader`，那个 404）
- 页面表格列出所有 FTP Collection：名字、总数、已发布、待发布
- 点 collection 名字链接 → `https://z-library.sk/uploader/collection-view?id=<id>`
- 列表每行是 `<a class="btnBookEdit">文件名</a>`，**显示的是文件名不是书名**
- 状态含义：`Fill out info`（缺必填）/ `Ready to publish`（可发）/ `Published` / `Duplicated` / `Error`

点某本：

```bash
act click "@e98"        # VOM ref，从 bsk snapshot 里拿
# 或
act click "a.btnBookEdit:has(...)"   # :has 不支持，改用 ref；多个同名元素会报 matched N elements
```

## 3. 查真实书目（别信文件名）

**如果上传的是 epub，先找本地源文件读内嵌 OPF，不要一本本搜。** 一次能拿到全部书的作者/出版社/出版日期/ISBN，
比 WebSearch 快一个数量级，而且不会编造：

```python
import zipfile, re, glob, os
for f in glob.glob(r"D:\path\to\*.epub"):
    z = zipfile.ZipFile(f)
    opf = [n for n in z.namelist() if n.lower().endswith(".opf")][0]
    raw = z.read(opf).decode("utf-8", "ignore")
    def tag(t):
        m = re.search(r"<dc:%s[^>]*>(.*?)</dc:%s>" % (t, t), raw, re.S)
        return re.sub(r"<[^>]+>", "", m.group(1)).strip() if m else ""
    ids = re.findall(r"<dc:identifier[^>]*>(.*?)</dc:identifier>", raw, re.S)
    print(os.path.basename(f), tag("title"), tag("creator"), tag("publisher"), tag("date"), ids)
```

注意 OPF 里的 `dc:date` 常常是电子版制作日期，`dc:publisher` 可能为空，ISBN 大概率缺失（微信读书导出的尤其如此）。
**缺失就留空，不要凭印象填 ISBN 或页数** —— Z-Library 只强制 Title / Author / Type of content。

PDF 类上传才需要 WebSearch 查图书馆 OPAC，关键词：

```
"<书名>" <作者> ISBN 出版社 页数
"<书名>" 丛书 出版年
```

优先看 `opac.*.edu.cn`、`opac.gzlib.gov.cn`、`linc.nus.edu.sg` 这类条目，能一次拿到 **ISBN / 出版社 / 出版年 / 页数 / 丛书 / 内容提要**。

## 4. 填字段

字段都有 `name`，直接用 CSS 选择器，比 ref 稳：

```bash
act fill "input[name='title']"     --value "书名"
act fill "input[name='author']"    --value "作者"          # 去掉"著/编"，多个作者用 ", " 分隔
act fill "input[name='publisher']" --value "出版社"
act fill "input[name='series']"    --value "丛书名"
act fill "input[name='year']"      --value "2001"
act fill "input[name='pages']"     --value "715"
act fill "input[name='isbn[]']"    --value "9627572578"    # ISBN-10 或 13 都行，不要带连字符
```

**标题署名（可选，用户明确要求时才加）**：格式由用户定，常见做法是在书名末尾用中点追加，
如 `书名 · 某某`。不建议用圆括号包署名 —— Z-Library 会把全角 `（）` 规范化成半角 `()`，
和书名自带的括号（如「增订本」「修订版」）连在一起会变成 `(增订本)(某某)`，很难看。

### 4.1 Category —— 最大的坑

Category 是个 `categoriesFilter` 树，**点分类名只会展开/折叠子分类，不会写入表单**，点 `a[href="/recently?cid=N"]` 也不生效（真实点击 + JS `.click()` 都试过，无效）。

真正的字段是 `select[name="categories[]"]`，初始只有 `<option value="0">`。可靠做法：

```javascript
// evaluate
const s = document.querySelector('select[name="categories[]"]');
[...s.querySelectorAll('option')].forEach(o => { if (o.value !== '0') o.remove(); });
const o = document.createElement('option');
o.value = '17'; o.text = 'History';       // id 从下拉的 li[data-id] 拿
s.appendChild(o);
s.value = '17';
s.dispatchEvent(new Event('change', { bubbles: true }));
```

保存后重开，按钮 label 会显示 `History`，说明后端认了。

常用分类 id（从 `li.categoriesFilter__listItem[data-name]` 的 `data-id` 读，可能随站点更新变化，用前确认一次）：

| 分类 | id |
|---|---|
| Arts | 1 |
| Business & Economics | 7 下的子项，需实测 |
| History | 17 |
| Fiction | 见 DOM |

抓法：

```javascript
[...document.querySelectorAll('li.categoriesFilter__listItem')]
  .filter(li => !li.dataset.parentId)
  .map(li => li.dataset.id + '=' + li.dataset.name).join(' | ')
```

### 4.2 Language（可用脚本直接写）

UI 是多选组件，点开再选要三步。**直接写隐藏字段最快**：

```javascript
const w = document.getElementById('wrapLanguage');
let c = w.querySelector('.multiselect-values');
if (!c) { c = document.createElement('div'); c.className = 'multiselect-values'; c.style.display = 'none'; w.appendChild(c); }
[...c.querySelectorAll('input[name="language"]')].forEach(e => e.remove());
const h = document.createElement('input');
h.type = 'hidden'; h.name = 'language'; h.value = 'chinese';
c.appendChild(h);
```

值用小写语言名：`chinese`、`english`、`japanese`。保存后重开会显示 `Chinese`，说明后端认了。
（第一种书没有这个 hidden input，需要自己建；建过之后保存一次，后面就自动有了。）

需要走 UI 时的选项文案：`Arabic Armenian Azerbaijani Bengali Chinese Dutch English French Georgian German Greek Hindi Indonesian Italian Japanese Korean Malaysian Pashto Polish Portuguese Russian Serbian Spanish Telugu Thai Traditional Chinese Turkish Ukrainian Urdu Vietnamese`。

### 4.3 Description（富文本 Trumbowyg）

**不要**用 `act fill "textarea[name='description']"` —— 写进了隐藏 textarea，界面 0/2000，保存丢失。
**不要**只用 `act fill "#description"` —— 第一次可能成功，第二次会被编辑器内部状态吞掉。

可靠做法，走编辑器 API：

```javascript
window.jQuery('#description').trumbowyg('html', '<p>第一段</p><p>第二段</p>')
```

写前先确认编辑器就绪：`!!(window.jQuery && window.jQuery.fn.trumbowyg)`。写完读 `document.getElementById('description').innerText.length` 核对。

简介模板（中文书）：

```
<p>【内容提要】…（来自图书馆 OPAC 的内容提要，改写通顺）</p>
<p>作者，编者。出版地：出版社，出版年。页数。</p>
<p>【版本说明】本版由 {{CONTRIBUTOR}} 整理，带可检索、可复制的文本层，版面经重新整理，便于阅读、检索与引用。</p>
<p>整理者公众号：{{YOUR_ACCOUNT}}（一句话介绍），欢迎关注交流。</p>
```

上限 2000 字符。

## 5. 保存与验证

```bash
bsk snapshot --session $SID | grep 'button "Save"'   # 拿 ref
act click "@e<N>"
```

保存后**必须重新打开条目验证**，不能只看"弹窗关了"：

```javascript
['title','author','publisher','series','year','pages','isbn[]']
  .map(n => n + '=' + (document.querySelector('[name="'+n+'"]')||{}).value).join('\n')
  + '\ncat=' + document.querySelector('li.searchResultFilter.categoriesFilter button .categoriesFilter__buttonLabel').textContent
  + '\ndescLen=' + document.getElementById('description').innerText.length
```

分类 / 简介这两项最容易"看起来填了但没存"，务必看这两行的值。

## 6. 封面

判断封面状态要看两件事，缺一不可：

1. `input[name="coverUpd"][value="book"]` 是否存在 —— 只说明「有一张封面被选中」
2. **那张封面是不是真的书影** —— Z-Library 会给缺封面的书自动生成一张纯色渐变 + 书名文字的占位封面
   （紫/粉/绿渐变，右下角带羽毛图案），它和真实书封一样会生成 `value="book"` 的 radio 并被默认选中

所以「`coverUpd[value=book]` 有值」**不等于**「有真封面」。判断只能靠打开弹窗目视：
选中的那张是扫描书影还是纯色渐变加文字。批量脚本无法可靠区分这点（封面在 shadow DOM 里用 blob 渲染，
DOM 侧读不到源图地址），有疑问就逐本截图看。

**不要**用 "Sorry, looks like the file cover isn't available" 判断 —— 那是每个弹窗都有的模板占位卡。

Z-Library 自带的两个补封面入口都不可靠：

- `Add cover using Fetch option` 按钮点了只是滚动到 ISBN 区域，不抓图
- ISBN 旁 `link "Fetch"` 对中文/港台旧书基本返回底部红条 `Results not found`（它只查 Google Books 一类库）

真正可行的是**上传图片**：`input[name="image"][type="file"]`，用 `bsk upload` 指向本地图片。

图片来源优先级：

1. **PDF 首页**（最好）——用户自己的扫描件首页通常就是书封，用 `pdftoppm -f 1 -l 1 -r 150 -png` 导出，裁掉多余留白
2. 孔夫子旧书网商品图 —— `curl -s <商品页>` 后 grep `kfzimg.com.*_b.jpg`（`_b` 是大图），但**实拍图带桌面背景和站方水印**，直接上传很丑，需要裁剪
3. 豆瓣图书封面 CDN（有则最干净）

找不到就别硬凑，明确告诉用户"这几本缺封面，需要从 PDF 首页提取"。

## 7. 批量操作技巧

列表页每行是 `<a class="btnBookEdit">`，用 jQuery 按序号点开，不用记 ref：

```javascript
window.jQuery('.btnBookEdit').eq(2).click();   // 打开第 3 本
```

关闭弹窗（**不要**用 Escape，会丢表单）：

```javascript
document.querySelector('button.close[data-dismiss="modal"]').click();
```

批量检查时用一个 IIFE 读五个值：`title`、`input[name="coverUpd"][value="book"]` 是否存在、`categoriesFilter__buttonLabel` 文本、`#description` 的 `innerText.length`、`input[name="language"]` 的值。配合 bash 循环逐本打开读取即可。

配合 bash 循环 `for i in 0 1 2 ... ; do 点开 → sleep 2 → 读 → 关闭 → sleep 1; done`，
一次能扫完全部书目。注意每步之间必须重新 sync（见第 1 节），且**弹窗刚打开时观察会失效**。

### 7.1 批量的真实节奏（实测数据）

- 弹窗打开后 **sleep 3 秒**就填表，成功率只有 20%（大量 `The strict observation changed before this action`）
- **sleep 7 秒**再加**同一段填表脚本重复执行 3 次**（幂等，覆盖同值无害），成功率 100%
- 23 本书跑完约 17 分钟，节奏是「开→7s→填×3→保存→3s」
- 保存和关闭都用 JS 按文本找按钮，不用记 ref（代码见本节开头）。

- 定位条目用**书名匹配**而不是 index（保存后列表可能重排）：
  `[...document.querySelectorAll('.btnBookEdit')].find(x => x.textContent.includes('书名')).click()`

## 8. 环境陷阱（踩过，别再踩）

**别轻易 `bsk update` 或重启 daemon。** 后果是：

1. `bsk update --yes` 能把 CLI 换掉，但 daemon 仍是旧版，提示要重启
2. `bsk daemon stop` 之后 `bsk daemon start` 在 Windows 沙盒里会报
   `cannot start an independent Windows daemon; the Job Object of this process does not allow breakaway ... 拒绝访问 (os error 5)`
3. 唯一的救法是 `bsk daemon start --foreground` 挂在一个持久后台任务里
4. daemon 换了端口/进程后，**浏览器扩展不会自动重连**（`bsk status` 显示 `browsers connected 0`），必须让用户在浏览器工具栏点一下扩展图标重连，否则后面所有命令都报 `no browsers connected`

**`bsk upload` 的已知失败**：CLI 0.4.2 配协议 ext 1.9 时，`--mode input` 报
`the browser could not attach the staged file to the input: {"code":-32000,"message":"Not allowed"}`，
`--mode drop` 报 `could not complete the native file drop: -32602 Not allowed`。两种模式都试过，
目标分别是 `input[name="image"]`、`#inputCoverUpload`、`.z-cover-holder`（加临时 id 精确定位），全部失败。
**根因是 CLI 与扩展的 protocol major 不匹配**（日志里刷 `kicked: protocol major mismatch (peer=1.9, local=2.0)`）。

**正确的解法是升级扩展，不是降级 CLI**：

1. `https://api.github.com/repos/Tencent/BrowserSkill/releases` 找到 `ext-v<版本>` 的
   `browser-skill-extension-v<版本>-chrome.zip`
2. 下载解压到本地固定目录（如 `bsk-ext-060`）
3. Edge 打开 `edge://extensions/` → 开「开发人员模式」→「加载解压缩的扩展」→ 选该目录
4. **停用旧版本扩展**，否则两个扩展抢同一个 daemon 连接
5. 新扩展点开确认端口（默认 52800）→「保存配对」

手动加载的扩展 ID 与商店版不同，`bsk browsers` 里的 INSTANCE 会变，
配对信息需重填。之后 `bsk upload` 立刻恢复正常（实测一次成功，封面回显尺寸并被自动选中）。

版本对齐关系（踩坑记录）：CLI/daemon 0.6.0 = protocol 2.0，需要扩展 0.6.0；
旧扩展 0.5.0 = protocol 1.9，只能配 CLI 0.4.2 的 protocol 1.8（当时靠 tolerant 兼容），换 daemon 就断。

## 9. 绝对不要做的事

- **不要按 `Escape`** 关弹窗 —— 会直接丢弃整个表单，白填。
- **不要连点两次 Save** —— 第一次超时就先 sync 看状态，写操作不重放。
- **不要自动点 Publish** —— 发布是对外动作，先汇报给用户确认。ISBN 与站内已有条目重复时会被判 `Duplicated`。
- 关弹窗用 `button "Close"`（ref 通常在 modal 顶部）或 `link "Discard"`。

## 10. 收尾

```bash
bsk session stop <sid>
```

批量场景建议：每本填完记录一行到工作日志（书名 / ISBN / 分类 / 是否保存成功），最后统一汇总给用户。
