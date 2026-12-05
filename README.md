# jingdianmingzhu · 墨韵书香书库

「墨韵书香」小程序使用的公版中国古典名著数据仓库。十部书全文，按回/篇拆章，简体标点整理。

## 数据

```
books/
├── index.json          书籍清单（书名、作者、章数、字数、封面配色等）
├── sanguoyanyi.json    三国演义   120 回
├── shuihuzhuan.json    水浒传     120 回
├── xiyouji.json        西游记     100 回
├── hongloumeng.json    红楼梦     120 回
├── rulinwaishi.json    儒林外史    55 回
├── fengshen.json       封神演义   100 回
├── yushimingyan.json   喻世明言    40 卷
├── laocanyouji.json    老残游记    20 回
├── fushengliuji.json   浮生六记     4 卷
└── liaozhaizhiyi.json  聊斋志异   497 篇
```

合计 10 部 / 1176 章 / 约 493 万字。

## 数据格式

`index.json`：

```json
{ "books": [ { "id": "sanguoyanyi", "title": "三国演义", "author": "罗贯中",
               "dynasty": "元末明初", "chapters": 120, "chars": 590965,
               "file": "books/sanguoyanyi.json", "intro": "…", "characters": [...] } ],
  "updatedAt": "2026-12-05T…" }
```

单本文件与小程序 `data.js` 的书籍对象同构：

```json
{ "id": "sanguoyanyi", "title": "三国演义", "author": "罗贯中", "dynasty": "元末明初",
  "category": "古典名著", "coverChar": "三", "coverColor": "#8C4A3C",
  "intro": "…", "background": "…", "authorIntro": "…",
  "characters": [ { "name": "诸葛亮", "desc": "…" } ],
  "chapters": [ { "id": "sanguoyanyi_1", "title": "第一回 …",
                  "original": ["段落1", "段落2"],
                  "summary": "", "appreciation": "", "analysis": "", "keywords": [] } ] }
```

## 页面怎么读

```
清单：https://cdn.jsdelivr.net/gh/noc233/jingdianmingzhu@main/books/index.json
单本：https://cdn.jsdelivr.net/gh/noc233/jingdianmingzhu@main/books/sanguoyanyi.json
```

`cdn.jsdelivr.net` 与 `fastly.jsdelivr.net` 互为备用；加 `?v=时间戳` 可绕过 CDN 缓存拿最新版本。

## 怎么更新

改仓库里的 JSON（GitHub 网页端直接编辑也行），提交到 `main`。页面下次启动按清单加载，最多等 CDN 缓存刷新（通常几分钟到 12 小时，带时间戳参数则立即生效）。

**要新增一本书，看 [ADD-BOOK.md](ADD-BOOK.md)**：里面有 JSON 模板、字段说明和常见错误清单。

## 授权

原文均为公有领域作品（作者逝世逾百年）。整理后的数据以 CC0 1.0 释出，可自由使用。

## 清洗说明

繁体转简体（OpenCC t2s，并修订「著/着」误用）；剔除源文件 BOM、重复回目行、Gutenberg 页眉页脚与维基文库模板；按全角缩进与句末标点重建段落，超长段落再拆；回次顺序校验，正文中「第四回中……」不会被误判为回目。