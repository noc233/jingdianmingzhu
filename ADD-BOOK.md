# 往书库里加一本书

三种方式，按你的熟练度选。

---

## 方式一：把 TXT 发给 AI，让它生成（最省事）

准备一个 TXT，格式随意，只要章节标题独立成行，比如：

```
第一回 宴桃园豪杰三结义 斩黄巾英雄首立功

话说天下大势，分久必合，合久必分。

（正文段落，一段一行或空行分段都行）
```

把文件发过去，说明"书名、作者、朝代"，会直接生成 `books/<id>.json` 和 `index.json` 里的那一条，你拷进仓库即可。

---

## 方式二：GitHub 网页端直接建（会复制粘贴就行）

### 第 1 步：新建书籍文件

1. 打开仓库 → 进入 `books` 目录
2. 右上角 **Add file** → **Create new file**
3. 文件名填 `<id>.json`，**id 必须全小写英文/数字**，例如 `xiyouji.json`、`rulinshine.json`
4. 粘贴下面的模板，改掉内容
5. 页面底部 **Commit changes**

### 第 2 步：模板

```json
{
  "id": "biancheng",
  "title": "边城",
  "author": "沈从文",
  "dynasty": "现代",
  "category": "现代经典",
  "coverChar": "边",
  "coverColor": "#5C7A6B",
  "intro": "一句话介绍，会显示在书籍详情页的内容提要里。",
  "background": "创作背景、版本情况，两三百字以内。",
  "authorIntro": "作者简介，一两句。",
  "characters": [
    { "name": "翠翠", "desc": "渡船老人的外孙女，全书的核心形象。" },
    { "name": "傩送", "desc": "船总家的二儿子，与翠翠互生情意。" }
  ],
  "chapters": [
    {
      "id": "biancheng_1",
      "title": "第一章",
      "original": ["第一段正文。", "第二段正文。", "第三段正文。"],
      "summary": "",
      "appreciation": "",
      "analysis": "",
      "keywords": []
    },
    {
      "id": "biancheng_2",
      "title": "第二章",
      "original": ["……"],
      "summary": "",
      "appreciation": "",
      "analysis": "",
      "keywords": []
    }
  ]
}
```

### 第 3 步：在清单里登记

打开 `books/index.json`，点右上角铅笔图标编辑，在 `"books": [` 后面加一条（注意用英文逗号分隔）：

```json
{
  "id": "biancheng",
  "title": "边城",
  "author": "沈从文",
  "dynasty": "现代",
  "category": "现代经典",
  "coverChar": "边",
  "coverColor": "#5C7A6B",
  "intro": "同上面书籍文件里的 intro",
  "background": "同上面",
  "authorIntro": "同上面",
  "characters": [ { "name": "翠翠", "desc": "……" } ],
  "chapters": 2,
  "chars": 120,
  "file": "books/biancheng.json",
  "rev": "2-120",
  "excerpt": "书架卡片上显示的第一段摘录，六十字以内。",
  "toc": ["第一章", "第二章"]
},
```

### 第 4 步：等一会儿，刷新页面

页面启动时会去取 `main` 的最新版本，所以提交后通常几十秒内就能看到。看不到就点书架顶部状态条的「刷新」，或者清一下浏览器缓存。

---

## 方式三：批量导入（一次加很多本）

把 TXT 都放在一个目录，用 README 里提到的脚本思路批量转换，或直接把整个目录发给 AI 处理。

---

## 字段说明

**书籍级**

| 字段 | 说明 |
|---|---|
| `id` | 唯一标识，全小写英文/数字，必须和文件名一致 |
| `title` | 书名 |
| `author` / `dynasty` | 作者、朝代，显示在卡片和详情页 |
| `category` | 分类，决定筛选标签：`古典名著` / `现代经典` |
| `coverChar` | 封面上的那个字，一般取书名首字 |
| `coverColor` | 封面底色，十六进制色值 |
| `intro` / `background` / `authorIntro` | 详情页三个分页的内容 |
| `characters` | 人物数组，每项 `{name, desc}`，可留空数组 |

**章节级**

| 字段 | 说明 |
|---|---|
| `id` | 格式 `<书籍id>_序号`，**全书唯一**，阅读进度按它记录 |
| `title` | 章节标题 |
| `original` | 正文**段落数组**，一段一个字符串，不要塞成一个大字符串 |
| `summary` / `appreciation` / `analysis` / `keywords` | 导读字段，留空也能读，AI 导读会现场生成 |

**清单条目额外字段**

| 字段 | 说明 |
|---|---|
| `chapters` | 章数（数字） |
| `chars` | 总字数（数字） |
| `file` | 必填 `books/<id>.json` |
| `rev` | 内容指纹，格式 `章数-字数`，改了正文就要同步改，否则用户本地缓存不会更新 |
| `excerpt` | 书架卡片摘录，六十字内 |
| `toc` | 章标题数组，顺序必须与书籍文件里的 `chapters` 一致 |

---

## 常见错误

1. **JSON 回车符**：`index.json` 里条目之间漏了逗号，整份清单会解析失败，书架退回本地藏书。改完先看状态条是不是变红。
2. **`id` 与文件名不一致**：书籍文件叫 `biancheng.json`，`file` 却写成 `books/biancheng2.json`，点开就报 404。
3. **章节 id 重复**：两章都用 `biancheng_1`，阅读进度会串台。
4. **`original` 写成一个长字符串**：正文会挤成一大段，朗读也只会一句读到底。必须是段落数组。
5. **`toc` 少一条**：目录和正文错位，点第八章进第九章。
6. **改了正文没改 `rev`**：老读者看到的是缓存版本，新读者正常。`rev` 里字数变了就说明要改。

---

## 需要我帮忙时

把「书名 + TXT 文件」发过来，说一句"加进书库"，我会生成两个文件并推上去，你什么都不用点。