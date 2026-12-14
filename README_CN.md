# Bing 壁纸数据爬虫与文档生成器

- [English Documentation](README.md)
- [中文文档](README_CN.md)

这是一个自动化的 Bing 壁纸数据收集和文档生成项目，支持多国家/地区的每日壁纸数据抓取、高清图片下载和 Markdown 文档生成。

## 🌟 主要功能

### 📊 数据抓取
- **多国家支持**：支持 34+ 个国家和地区的 Bing 壁纸数据
- **每日自动更新**：通过 GitHub Actions 每天 23:01 UTC 自动运行
- **数据完整性**：保存完整的壁纸元数据，包括标题、版权信息、描述等

### 🖼️ 图片下载
- **高清壁纸**：自动下载 UHD 超高清版本壁纸
- **智能去重**：基于 MD5 哈希值自动检测和删除重复图片
- **增量下载**：只下载新增的壁纸，避免重复下载
- **文件管理**：使用 MD5 值作为文件名，便于管理和去重

### 📝 文档生成
- **自动化文档**：为每个国家生成专门的 Markdown 文档
- **响应式布局**：3列网格布局，适配不同屏幕尺寸
- **多时间维度**：支持今日壁纸、最近30天、按年月归档浏览
- **多语言支持**：支持多种语言的界面文本

## 🗂️ 项目结构

```
项目根目录/
├── .github/workflows/          # GitHub Actions 工作流
│   └── python-app.yml         # 自动化任务配置
├── crawl/                     # 爬虫脚本目录
│   ├── bing_data.py          # 数据抓取脚本
│   ├── download_wallpapers_action.py  # 壁纸下载脚本（Actions版）
│   ├── download_wallpapers.py # 壁纸下载脚本（本地版）
│   ├── generate_markdown.py  # Markdown文档生成脚本
│   ├── generate_readme.py    # README生成脚本
│   └── deduplicate_images.py # 图片去重工具
├── jsonc/                     # 壁纸数据存储
│   ├── us/bing.jsonc         # 美国壁纸数据
│   ├── cn/bing.jsonc         # 中国壁纸数据
│   └── ...                   # 其他国家数据
├── images/                    # 下载的壁纸图片
│   ├── {md5}.jpg             # 以MD5命名的图片文件
│   └── ...
├── markdown/                  # 生成的文档
│   ├── wallpaper-list-us.md  # 美国壁纸文档
│   ├── wallpaper-list-cn.md  # 中国壁纸文档
│   └── ...                   # 其他国家文档
├── messages/                  # 国际化文本
│   ├── us.json               # 英文界面文本
│   ├── cn.json               # 中文界面文本
│   └── ...
├── templates/                 # README模板文件
│   ├── README_template.md    # 英文README模板
│   └── README_CN_template.md # 中文README模板
├── README.md                  # 项目说明文档（自动生成）
└── README_CN.md              # 中文说明文档（自动生成）
```

## 🚀 核心脚本说明

### `bing_data.py` - 数据抓取脚本
- **功能**：从 Bing API 抓取每日壁纸数据
- **输出**：保存到 `jsonc/{country}/bing.jsonc`
- **特性**：
  - 支持 34+ 个国家和地区
  - 自动处理 API 响应和错误
  - 保持数据的时间顺序（最新在前）
  - 增量更新，避免重复数据

### `download_wallpapers_action.py` - 壁纸下载脚本
- **功能**：下载高清壁纸图片并管理文件
- **特性**：
  - **智能跳过**：检查 JSON 中的 `md5` 字段，已下载的跳过
  - **URL构建**：`https://www.bing.com{urlbase}_UHD.jpg`
  - **MD5管理**：计算图片MD5值，用作文件名和去重标识
  - **自动去重**：相同MD5的图片自动删除重复文件
  - **数据更新**：将MD5值写回JSON数据中

### `generate_markdown.py` - 文档生成脚本
- **功能**：生成美观的 Markdown 壁纸文档
- **输出**：保存到 `markdown/wallpaper-list-{country}.md`
- **特性**：
  - **今日壁纸**：展示当天的特色壁纸
  - **最近30天**：3列网格布局展示最近壁纸
  - **归档导航**：按年月组织的历史壁纸浏览
  - **响应式设计**：适配不同设备的显示效果
  - **多语言支持**：根据国家显示对应语言的界面

### `generate_readme.py` - README生成脚本
- **功能**：自动生成中英文README文档
- **输入**：从 `templates/README_template.md` 和 `templates/README_CN_template.md` 读取模板
- **输出**：更新项目根目录的 `README.md` 和 `README_CN.md`
- **特性**：
  - **基于模板**：使用模板文件避免覆盖基础内容
  - **国家链接**：生成所有国家壁纸文档的链接
  - **今日壁纸**：嵌入今日特色壁纸（英文版显示美国，中文版显示中国）
  - **双语支持**：同时生成英文和中文版本
  - **自动更新**：与其他自动化任务一起每日运行

## ⚙️ 自动化工作流

GitHub Actions 每天自动执行以下步骤：

1. **🔄 检出代码** - 获取最新的项目代码
2. **🐍 设置Python环境** - 配置Python运行环境
3. **📦 安装依赖** - 安装 `requests` 等必要库
4. **📊 抓取数据** - 运行 `bing_data.py` 获取最新壁纸数据
5. **🖼️ 下载图片** - 运行 `download_wallpapers_action.py` 下载新壁纸
6. **📝 生成文档** - 运行 `generate_markdown.py` 更新Markdown文档
7. **📄 生成README** - 运行 `generate_readme.py` 更新项目README文件
8. **💾 提交更改** - 自动提交并推送所有更新

## 🌍 支持的国家和地区

项目支持以下 34 个国家和地区：

| 代码 | 国家/地区 | 代码 | 国家/地区 | 代码 | 国家/地区 |
|------|-----------|------|-----------|------|-----------|
| `ar` | [🇦🇷 阿根廷](markdown/wallpaper-list-ar.md) | `au` | [🇦🇺 澳大利亚](markdown/wallpaper-list-au.md) | `br` | [🇧🇷 巴西](markdown/wallpaper-list-br.md) | 
| `ca` | [🇨🇦 加拿大](markdown/wallpaper-list-ca.md) | `cn` | [🇨🇳 中国](markdown/wallpaper-list-cn.md) | `cz` | [🇨🇿 捷克](markdown/wallpaper-list-cz.md) | 
| `de` | [🇩🇪 德国](markdown/wallpaper-list-de.md) | `dk` | [🇩🇰 丹麦](markdown/wallpaper-list-dk.md) | `es` | [🇪🇸 西班牙](markdown/wallpaper-list-es.md) | 
| `fi` | [🇫🇮 芬兰](markdown/wallpaper-list-fi.md) | `fr` | [🇫🇷 法国](markdown/wallpaper-list-fr.md) | `gb` | [🇬🇧 英国](markdown/wallpaper-list-gb.md) | 
| `gr` | [🇬🇷 希腊](markdown/wallpaper-list-gr.md) | `hk` | [🇭🇰 香港](markdown/wallpaper-list-hk.md) | `id` | [🇮🇩 印度尼西亚](markdown/wallpaper-list-id.md) | 
| `in` | [🇮🇳 印度](markdown/wallpaper-list-in.md) | `it` | [🇮🇹 意大利](markdown/wallpaper-list-it.md) | `jp` | [🇯🇵 日本](markdown/wallpaper-list-jp.md) | 
| `kr` | [🇰🇷 韩国](markdown/wallpaper-list-kr.md) | `my` | [🇲🇾 马来西亚](markdown/wallpaper-list-my.md) | `nl` | [🇳🇱 荷兰](markdown/wallpaper-list-nl.md) | 
| `no` | [🇳🇴 挪威](markdown/wallpaper-list-no.md) | `pl` | [🇵🇱 波兰](markdown/wallpaper-list-pl.md) | `pt` | [🇵🇹 葡萄牙](markdown/wallpaper-list-pt.md) | 
| `ru` | [🇷🇺 俄罗斯](markdown/wallpaper-list-ru.md) | `se` | [🇸🇪 瑞典](markdown/wallpaper-list-se.md) | `sg` | [🇸🇬 新加坡](markdown/wallpaper-list-sg.md) | 
| `th` | [🇹🇭 泰国](markdown/wallpaper-list-th.md) | `tr` | [🇹🇷 土耳其](markdown/wallpaper-list-tr.md) | `tw` | [🇹🇼 台湾](markdown/wallpaper-list-tw.md) | 
| `ua` | [🇺🇦 乌克兰](markdown/wallpaper-list-ua.md) | `us` | [🇺🇸 美国](markdown/wallpaper-list-us.md) | `vn` | [🇻🇳 越南](markdown/wallpaper-list-vn.md) | 
| `za` | [🇿🇦 南非](markdown/wallpaper-list-za.md) |  |  |
## 🛠️ 本地使用

### 环境要求
- Python 3.7+
- `requests` 库

### 安装依赖
```bash
pip install requests
```

### 手动执行

```bash
# 1. 抓取壁纸数据
python crawl/bing_data.py

# 2. 下载壁纸图片
python crawl/download_wallpapers_action.py

# 3. 生成Markdown文档
python crawl/generate_markdown.py

# 4. 生成README文档
python crawl/generate_readme.py
```

### 图片去重工具
```bash
# 清理重复的图片文件
python crawl/deduplicate_images.py
```

## 📋 生成的文档特性

每个生成的 Markdown 文档包含：

### 🎯 今日壁纸
- 高清壁纸预览图
- 详细描述和版权信息
- 点击查看详情页面链接

### 📅 最近30天
- 3列响应式网格布局
- 每张壁纸的缩略图和基本信息
- 格式化的日期显示

### 🗃️ 归档导航
- 按年份分组的月份导航
- 当前月份高亮显示
- 美观的按钮样式设计

### 🌐 多语言支持
- 根据国家自动选择界面语言
- 支持英文、中文、德文、法文、日文等
- 可扩展的国际化框架

## 🔧 配置说明

### GitHub Actions 配置
工作流配置文件：`.github/workflows/python-app.yml`

```yaml
name: Generate Bing Wallpaper Json Auto
on:
  schedule:
    - cron: '1 23 * * *'  # 每天23:01 UTC执行
  workflow_dispatch:      # 支持手动触发

jobs:
  download_and_push:
    runs-on: ubuntu-latest
    steps:
      - name: run bingjson
        run: python crawl/bing_data.py
      - name: Download wallpaper images
        run: python crawl/download_wallpapers_action.py
      - name: Generate markdown documents
        run: python crawl/generate_markdown.py
      - name: Generate README documents
        run: python crawl/generate_readme.py
      - name: Commit and Push
        run: |
          git add .
          git commit -m "Update wallpaper data and markdown at $(date)"
          git push
```

### 数据格式
每个壁纸数据项包含以下字段：
- `startdate` / `enddate`：壁纸的开始和结束日期
- `url` / `urlbase`：壁纸的URL信息
- `copyright`：版权信息
- `title`：壁纸标题
- `md5`：图片文件的MD5哈希值（下载后添加）
- `MediaContent`：媒体内容详细信息

## 🎨 特色功能

### 智能下载管理
- ✅ **增量下载**：只下载没有 `md5` 字段的新壁纸
- ✅ **自动去重**：基于MD5哈希避免重复图片
- ✅ **错误处理**：网络异常时优雅处理，不中断流程
- ✅ **详细日志**：提供清晰的处理进度和结果统计

### 文档生成优化
- ✅ **响应式设计**：适配桌面和移动设备
- ✅ **SEO友好**：结构化的标题和元数据
- ✅ **快速加载**：优化的图片链接和布局
- ✅ **用户体验**：直观的导航和浏览体验

### 自动化运维
- ✅ **定时执行**：每日自动更新，无需人工干预
- ✅ **错误监控**：GitHub Actions 提供执行状态监控
- ✅ **版本控制**：所有更改都有完整的Git历史记录
- ✅ **可扩展性**：易于添加新的国家和功能

## 📈 项目统计

- **支持国家**：34+ 个国家和地区
- **数据格式**：JSON/JSONC 结构化存储
- **图片质量**：UHD 超高清（通常 3840x2160 或更高）
- **更新频率**：每日自动更新
- **文档格式**：Markdown，GitHub 完美兼容

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request 来改进这个项目！

## 📄 许可证

本项目仅用于学习和研究目的。所有壁纸版权归 Microsoft Bing 和相应的摄影师/版权所有者所有。

---

*最后更新：2025年8月*

## 🌍 各国壁纸链接

点击下方链接查看各国的壁纸：

| [🇦🇷 阿根廷](https://bing.codexun.com/ar) | [🇦🇺 澳大利亚](https://bing.codexun.com/au) | [🇧🇷 巴西](https://bing.codexun.com/br) | [🇨🇦 加拿大](https://bing.codexun.com/ca) | [🇨🇳 中国](https://bing.codexun.com/cn) | 
|:---:|:---:|:---:|:---:|:---:|
| [🇨🇿 捷克](https://bing.codexun.com/cz) | [🇩🇪 德国](https://bing.codexun.com/de) | [🇩🇰 丹麦](https://bing.codexun.com/dk) | [🇪🇸 西班牙](https://bing.codexun.com/es) | [🇫🇮 芬兰](https://bing.codexun.com/fi) | 
| [🇫🇷 法国](https://bing.codexun.com/fr) | [🇬🇧 英国](https://bing.codexun.com/gb) | [🇬🇷 希腊](https://bing.codexun.com/gr) | [🇭🇰 香港](https://bing.codexun.com/hk) | [🇮🇩 印度尼西亚](https://bing.codexun.com/id) | 
| [🇮🇳 印度](https://bing.codexun.com/in) | [🇮🇹 意大利](https://bing.codexun.com/it) | [🇯🇵 日本](https://bing.codexun.com/jp) | [🇰🇷 韩国](https://bing.codexun.com/kr) | [🇲🇾 马来西亚](https://bing.codexun.com/my) | 
| [🇳🇱 荷兰](https://bing.codexun.com/nl) | [🇳🇴 挪威](https://bing.codexun.com/no) | [🇵🇱 波兰](https://bing.codexun.com/pl) | [🇵🇹 葡萄牙](https://bing.codexun.com/pt) | [🇷🇺 俄罗斯](https://bing.codexun.com/ru) | 
| [🇸🇪 瑞典](https://bing.codexun.com/se) | [🇸🇬 新加坡](https://bing.codexun.com/sg) | [🇹🇭 泰国](https://bing.codexun.com/th) | [🇹🇷 土耳其](https://bing.codexun.com/tr) | [🇹🇼 台湾](https://bing.codexun.com/tw) | 
| [🇺🇦 乌克兰](https://bing.codexun.com/ua) | [🇺🇸 美国](https://bing.codexun.com/us) | [🇻🇳 越南](https://bing.codexun.com/vn) | [🇿🇦 南非](https://bing.codexun.com/za) |  | 


## 今日壁纸

[![观鸟爱好者，集合！](https://www.bing.com/th?id=OHR.CarduelisFlammea_ZH-CN6704504459_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261214)

**观鸟爱好者，集合！**

一只白腰朱顶雀落在桤木枝上寻找食物，为这幅冬日景象增添了一抹亮色。在北方食物匮乏的某些年份，这些体型小巧的冬季雀鸟会大群飞抵加拿大各地和美国北部。人们有时能在自家后院的喂鸟器旁看到它们；它们也是眼光敏锐的观鸟爱好者在今天开始的奥杜邦圣诞节鸟类统计中追踪的数百种鸟类之一。这项活动汇集了数千名志愿者，他们在12月14日至1月5日之间，选定所在地区指定的一天，记录自己看到或听到的每一种鸟。从美洲隼到斑尾鵟，数百种鸟类都会被纳入统计，帮助人们追踪鸟类种群数量和迁徙模式。

*© Marie Read/Minden Pictures (Bing China)*

---

## 最近30天

| | | |
|:---:|:---:|:---:|
| [![观鸟爱好者，集合！](https://www.bing.com/th?id=OHR.CarduelisFlammea_ZH-CN6704504459_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261214) | [![身形虽小，强健坚韧](https://www.bing.com/th?id=OHR.FourGait_ZH-CN9285391293_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261213) | [![礼赞节日宠儿](https://www.bing.com/th?id=OHR.PoinsettiaSparkle_ZH-CN6550906902_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261212) | 
| **[观鸟爱好者，集合！](https://bing.codexun.com/cn/detail/20261214)**<br>暴风雪中栖息在桤木上的白腰朱顶雀，纽约，美国<br>*2026-12-14* | **[身形虽小，强健坚韧](https://bing.codexun.com/cn/detail/20261213)**<br>夕阳下的冰岛马<br>*2026-12-13* | **[礼赞节日宠儿](https://bing.codexun.com/cn/detail/20261212)**<br>一品红植株<br>*2026-12-12* | 
| [![礼赞大自然的巨人](https://www.bing.com/th?id=OHR.ChoptaTrek_ZH-CN8677683769_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261211) | [![荒野的呼吸](https://www.bing.com/th?id=OHR.CheshireDeer_ZH-CN4262413621_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261210) | [![历史的金色光芒](https://www.bing.com/th?id=OHR.TempleApollo_ZH-CN4760088491_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261209) | 
| **[礼赞大自然的巨人](https://bing.codexun.com/cn/detail/20261211)**<br>喜马拉雅山群峰全景，摄于乔普塔，北阿坎德邦，印度<br>*2026-12-11* | **[荒野的呼吸](https://bing.codexun.com/cn/detail/20261210)**<br>黎明时分的黇鹿，柴郡，英格兰<br>*2026-12-10* | **[历史的金色光芒](https://bing.codexun.com/cn/detail/20261209)**<br>阿波罗神庙，锡德古城，安塔利亚，土耳其<br>*2026-12-09* | 
| [![北极光之舞](https://www.bing.com/th?id=OHR.LaplandTree_ZH-CN4766952241_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261208) | [![冬日的静谧雪境](https://www.bing.com/th?id=OHR.DaxueY26_ZH-CN4028726564_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261207) | [![童话般的全景](https://www.bing.com/th?id=OHR.BlueDanube_ZH-CN4053999132_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261206) | 
| **[北极光之舞](https://bing.codexun.com/cn/detail/20261208)**<br>北极光下白雪覆盖的森林，莱维，拉普兰，芬兰<br>*2026-12-08* | **[冬日的静谧雪境](https://bing.codexun.com/cn/detail/20261207)**<br>喀纳斯冬日雪景，新疆，中国<br>*2026-12-07* | **[童话般的全景](https://bing.codexun.com/cn/detail/20261206)**<br>俯瞰多瑙河的渔人堡，布达佩斯，匈牙利<br>*2026-12-06* | 
| [![水岸边的生命](https://www.bing.com/th?id=OHR.SanibelMangroves_ZH-CN3894715519_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261205) | [![让野外的斑点身影长存](https://www.bing.com/th?id=OHR.CheetahLove_ZH-CN3674247757_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261204) | [![扎根历史](https://www.bing.com/th?id=OHR.FicasBenghalensis_ZH-CN3012138144_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261203) | 
| **[水岸边的生命](https://bing.codexun.com/cn/detail/20261205)**<br>鲍曼海滩红树林运河，萨尼贝尔岛，佛罗里达州，美国<br>*2026-12-05* | **[让野外的斑点身影长存](https://bing.codexun.com/cn/detail/20261204)**<br>雌猎豹与幼崽，桑布鲁地区，肯尼亚<br>*2026-12-04* | **[扎根历史](https://bing.codexun.com/cn/detail/20261203)**<br>拱门遗迹上的孟加拉榕，伦滕波尔国家公园，印度<br>*2026-12-03* | 
| [![瓦莱塔的黎明](https://www.bing.com/th?id=OHR.ValettaSunrise_ZH-CN2806828520_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261202) | [![帝企鹅的家园](https://www.bing.com/th?id=OHR.EmperorAntarctica_ZH-CN2597241765_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261201) | [![滑移中的斯凯岛](https://www.bing.com/th?id=OHR.QuiraingSkye_ZH-CN0793055710_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261130) | 
| **[瓦莱塔的黎明](https://bing.codexun.com/cn/detail/20261202)**<br>瓦莱塔历史名城，马耳他<br>*2026-12-02* | **[帝企鹅的家园](https://bing.codexun.com/cn/detail/20261201)**<br>帝企鹅，毛德皇后地，南极洲<br>*2026-12-01* | **[滑移中的斯凯岛](https://bing.codexun.com/cn/detail/20261130)**<br>奎雷英，特罗特尼什半岛，斯凯岛，苏格兰<br>*2026-11-30* | 
| [![掠过海面](https://www.bing.com/th?id=OHR.SommaroyBridge_ZH-CN0060105443_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261129) | [![跨越时光的桥梁](https://www.bing.com/th?id=OHR.VltavaPrague_ZH-CN9898139716_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261128) | [![灰金交织的峡谷](https://www.bing.com/th?id=OHR.FaceCanyon_ZH-CN9505064248_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261127) | 
| **[掠过海面](https://bing.codexun.com/cn/detail/20261129)**<br>俯瞰挪威特罗姆瑟的索马若伊大桥<br>*2026-11-29* | **[跨越时光的桥梁](https://bing.codexun.com/cn/detail/20261128)**<br>捷克布拉格老城区与伏尔塔瓦河<br>*2026-11-28* | **[灰金交织的峡谷](https://bing.codexun.com/cn/detail/20261127)**<br>夕阳下的孤峰，鲍威尔湖脸峡谷，犹他州，美国<br>*2026-11-27* | 
| [![彩虹落下的地方](https://www.bing.com/th?id=OHR.RFHilo_ZH-CN5962114314_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261126) | [![美国西南部的一场雪](https://www.bing.com/th?id=OHR.SunsetPoint_ZH-CN5737034685_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261125) | [![秋日的保护色](https://www.bing.com/th?id=OHR.CairngormsSquirrel_ZH-CN0941302869_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261124) | 
| **[彩虹落下的地方](https://bing.codexun.com/cn/detail/20261126)**<br>怀卢库河上的彩虹瀑布，希洛市，夏威夷州，美国<br>*2026-11-26* | **[美国西南部的一场雪](https://bing.codexun.com/cn/detail/20261125)**<br>日落观景点，布莱斯峡谷国家公园，犹他州<br>*2026-11-25* | **[秋日的保护色](https://bing.codexun.com/cn/detail/20261124)**<br>红松鼠，凯恩戈姆斯国家公园，苏格兰高地<br>*2026-11-24* | 
| [![自然中的几何之美](https://www.bing.com/th?id=OHR.FibonacciFern_ZH-CN3882237848_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261123) | [![海浪间的庇护所](https://www.bing.com/th?id=OHR.JustaHermitage_ZH-CN3751022621_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261122) | [![陶瓦屋顶下的梦](https://www.bing.com/th?id=OHR.RedNice_ZH-CN3518429866_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261121) | 
| **[自然中的几何之美](https://bing.codexun.com/cn/detail/20261123)**<br>蕨类植物的卷曲嫩叶<br>*2026-11-23* | **[海浪间的庇护所](https://bing.codexun.com/cn/detail/20261122)**<br>西班牙坎塔布里亚自治区的圣胡斯塔隐修院与小教堂<br>*2026-11-22* | **[陶瓦屋顶下的梦](https://bing.codexun.com/cn/detail/20261121)**<br>法国普罗旺斯-阿尔卑斯-蔚蓝海岸大区尼斯<br>*2026-11-21* | 
| [![在峡湾中大快朵颐](https://www.bing.com/th?id=OHR.Megaptera_ZH-CN3361807823_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261120) | [![思想在此成形](https://www.bing.com/th?id=OHR.KnowledgeSculpture_ZH-CN3168800853_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261119) | [![从黄昏狩猎到黎明](https://www.bing.com/th?id=OHR.BarnOwlsUnite_ZH-CN2930153291_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261118) | 
| **[在峡湾中大快朵颐](https://bing.codexun.com/cn/detail/20261120)**<br>正在潜水的座头鲸，挪威北部特罗姆斯的克瓦尔岛<br>*2026-11-20* | **[思想在此成形](https://bing.codexun.com/cn/detail/20261119)**<br>雕塑《知识之躯》，由豪梅·普兰萨创作，位于德国法兰克福的法兰克福歌德大学<br>*2026-11-19* | **[从黄昏狩猎到黎明](https://bing.codexun.com/cn/detail/20261118)**<br>一对仓鸮<br>*2026-11-18* | 
| [![走进广阔的大自然](https://www.bing.com/th?id=OHR.TrailCedars_ZH-CN2670680285_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261117) | [![历经岁月，屹立不倒](https://www.bing.com/th?id=OHR.GilaCliff_ZH-CN2393001519_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261116) | [![霜染枝叶](https://www.bing.com/th?id=OHR.FirstFrost_ZH-CN2219029557_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/cn/detail/20261115) | 
| **[走进广阔的大自然](https://bing.codexun.com/cn/detail/20261117)**<br>雪松林步道，冰川国家公园，蒙大拿州，美国<br>*2026-11-17* | **[历经岁月，屹立不倒](https://bing.codexun.com/cn/detail/20261116)**<br>美国新墨西哥州吉拉悬崖民居国家纪念地<br>*2026-11-16* | **[霜染枝叶](https://bing.codexun.com/cn/detail/20261115)**<br>覆霜的红叶杜鹃<br>*2026-11-15* | 


---

## 按年份浏览壁纸档案

### 2026
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(80px, 1fr)); gap: 6px; margin: 12px 0;">
<a href="https://bing.codexun.com/cn/archive/202612" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f3f4f6; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease; font-weight: 500;">202612</a>
<a href="https://bing.codexun.com/cn/archive/202611" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202611</a>
<a href="https://bing.codexun.com/cn/archive/202610" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202610</a>
<a href="https://bing.codexun.com/cn/archive/202609" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202609</a>
<a href="https://bing.codexun.com/cn/archive/202608" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202608</a>
<a href="https://bing.codexun.com/cn/archive/202607" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202607</a>
<a href="https://bing.codexun.com/cn/archive/202606" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202606</a>
<a href="https://bing.codexun.com/cn/archive/202605" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202605</a>
<a href="https://bing.codexun.com/cn/archive/202604" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202604</a>
<a href="https://bing.codexun.com/cn/archive/202603" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202603</a>
<a href="https://bing.codexun.com/cn/archive/202602" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202602</a>
<a href="https://bing.codexun.com/cn/archive/202601" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202601</a>
</div>

### 2025
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(80px, 1fr)); gap: 6px; margin: 12px 0;">
<a href="https://bing.codexun.com/cn/archive/202512" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202512</a>
<a href="https://bing.codexun.com/cn/archive/202511" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202511</a>
<a href="https://bing.codexun.com/cn/archive/202510" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202510</a>
<a href="https://bing.codexun.com/cn/archive/202509" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202509</a>
<a href="https://bing.codexun.com/cn/archive/202508" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202508</a>
<a href="https://bing.codexun.com/cn/archive/202507" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202507</a>
<a href="https://bing.codexun.com/cn/archive/202506" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202506</a>
</div>



---