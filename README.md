# Bing Wallpaper Data Crawler and Markdown Generator

- [English Documentation](README.md)
- [中文文档](README_CN.md)

An automated Bing wallpaper data collection and documentation generation project that supports daily wallpaper data crawling, high-definition image downloading, and Markdown document generation for 34+ countries and regions.

## 🌟 Key Features

### 📊 Data Crawling
- **Multi-Country Support**: Supports 34+ countries and regions for Bing wallpaper data
- **Daily Auto-Update**: Automatically runs daily at 23:01 UTC via GitHub Actions
- **Data Integrity**: Saves complete wallpaper metadata including titles, copyright info, descriptions, etc.

### 🖼️ Image Download
- **High-Definition Wallpapers**: Automatically downloads UHD ultra-high-definition wallpapers
- **Smart Deduplication**: Automatically detects and removes duplicate images based on MD5 hash
- **Incremental Download**: Only downloads new wallpapers, avoiding duplicates
- **File Management**: Uses MD5 values as filenames for easy management and deduplication

### 📝 Document Generation
- **Automated Documentation**: Generates dedicated Markdown documents for each country
- **Responsive Layout**: 3-column grid layout that adapts to different screen sizes
- **Multi-Time Dimensions**: Supports today's wallpaper, recent 30 days, and archive browsing by year/month
- **Multilingual Support**: Supports interface text in multiple languages

## 🗂️ Project Structure

```
Project Root/
├── .github/workflows/          # GitHub Actions workflows
│   └── python-app.yml         # Automation task configuration
├── crawl/                     # Crawler scripts directory
│   ├── bing_data.py          # Data crawling script
│   ├── download_wallpapers_action.py  # Wallpaper download script (Actions version)
│   ├── download_wallpapers.py # Wallpaper download script (Local version)
│   ├── generate_markdown.py  # Markdown document generation script
│   ├── generate_readme.py    # README generation script
│   └── deduplicate_images.py # Image deduplication tool
├── jsonc/                     # Wallpaper data storage
│   ├── us/bing.jsonc         # US wallpaper data
│   ├── cn/bing.jsonc         # China wallpaper data
│   └── ...                   # Other country data
├── images/                    # Downloaded wallpaper images
│   ├── {md5}.jpg             # Image files named with MD5
│   └── ...
├── markdown/                  # Generated documents
│   ├── wallpaper-list-us.md  # US wallpaper document
│   ├── wallpaper-list-cn.md  # China wallpaper document
│   └── ...                   # Other country documents
├── messages/                  # Internationalization text
│   ├── us.json               # English interface text
│   ├── cn.json               # Chinese interface text
│   └── ...
├── templates/                 # README template files
│   ├── README_template.md    # English README template
│   └── README_CN_template.md # Chinese README template
├── README.md                  # Project documentation (auto-generated)
└── README_CN.md              # Chinese documentation (auto-generated)
```

## 🚀 Core Scripts

### `bing_data.py` - Data Crawling Script
- **Function**: Crawls daily wallpaper data from Bing API
- **Output**: Saves to `jsonc/{country}/bing.jsonc`
- **Features**:
  - Supports 34+ countries and regions
  - Automatic API response and error handling
  - Maintains chronological order (newest first)
  - Incremental updates, avoiding duplicate data

### `download_wallpapers_action.py` - Wallpaper Download Script
- **Function**: Downloads high-definition wallpaper images and manages files
- **Features**:
  - **Smart Skip**: Checks `md5` field in JSON, skips already downloaded items
  - **URL Construction**: `https://www.bing.com{urlbase}_UHD.jpg`
  - **MD5 Management**: Calculates image MD5 value, used as filename and deduplication identifier
  - **Auto Deduplication**: Automatically deletes duplicate files with same MD5
  - **Data Update**: Writes MD5 value back to JSON data

### `generate_markdown.py` - Document Generation Script
- **Function**: Generates beautiful Markdown wallpaper documents
- **Output**: Saves to `markdown/wallpaper-list-{country}.md`
- **Features**:
  - **Today's Wallpaper**: Showcases the featured wallpaper of the day
  - **Recent 30 Days**: 3-column grid layout showing recent wallpapers
  - **Archive Navigation**: Historical wallpaper browsing organized by year/month
  - **Responsive Design**: Display effects adapted to different devices
  - **Multilingual Support**: Displays interface in corresponding language based on country

### `generate_readme.py` - README Generation Script
- **Function**: Automatically generates bilingual README documents
- **Input**: Reads from `templates/README_template.md` and `templates/README_CN_template.md`
- **Output**: Updates `README.md` and `README_CN.md` in project root
- **Features**:
  - **Template-Based**: Uses template files to avoid overwriting base content
  - **Country Links**: Generates links to all country wallpaper documents
  - **Today's Wallpaper**: Embeds today's featured wallpaper (US for English, CN for Chinese)
  - **Bilingual Support**: Generates both English and Chinese versions
  - **Auto-Update**: Runs daily with other automation tasks

## ⚙️ Automated Workflow

GitHub Actions automatically executes the following steps daily:

1. **🔄 Checkout Code** - Get the latest project code
2. **🐍 Setup Python Environment** - Configure Python runtime environment
3. **📦 Install Dependencies** - Install necessary libraries like `requests`
4. **📊 Crawl Data** - Run `bing_data.py` to get latest wallpaper data
5. **🖼️ Download Images** - Run `download_wallpapers_action.py` to download new wallpapers
6. **📝 Generate Documents** - Run `generate_markdown.py` to update Markdown documents
7. **📄 Generate README** - Run `generate_readme.py` to update project README files
8. **💾 Commit Changes** - Automatically commit and push all updates

## 🌍 Supported Countries and Regions

The project supports the following 34 countries and regions:

| Code | Country/Region | Code | Country/Region | Code | Country/Region |
|------|----------------|------|----------------|------|----------------|
| `ar` | [🇦🇷 Argentina](markdown/wallpaper-list-ar.md) | `au` | [🇦🇺 Australia](markdown/wallpaper-list-au.md) | `br` | [🇧🇷 Brazil](markdown/wallpaper-list-br.md) | 
| `ca` | [🇨🇦 Canada](markdown/wallpaper-list-ca.md) | `cn` | [🇨🇳 China](markdown/wallpaper-list-cn.md) | `cz` | [🇨🇿 Czech Republic](markdown/wallpaper-list-cz.md) | 
| `de` | [🇩🇪 Germany](markdown/wallpaper-list-de.md) | `dk` | [🇩🇰 Denmark](markdown/wallpaper-list-dk.md) | `es` | [🇪🇸 Spain](markdown/wallpaper-list-es.md) | 
| `fi` | [🇫🇮 Finland](markdown/wallpaper-list-fi.md) | `fr` | [🇫🇷 France](markdown/wallpaper-list-fr.md) | `gb` | [🇬🇧 United Kingdom](markdown/wallpaper-list-gb.md) | 
| `gr` | [🇬🇷 Greece](markdown/wallpaper-list-gr.md) | `hk` | [🇭🇰 Hong Kong](markdown/wallpaper-list-hk.md) | `id` | [🇮🇩 Indonesia](markdown/wallpaper-list-id.md) | 
| `in` | [🇮🇳 India](markdown/wallpaper-list-in.md) | `it` | [🇮🇹 Italy](markdown/wallpaper-list-it.md) | `jp` | [🇯🇵 Japan](markdown/wallpaper-list-jp.md) | 
| `kr` | [🇰🇷 South Korea](markdown/wallpaper-list-kr.md) | `my` | [🇲🇾 Malaysia](markdown/wallpaper-list-my.md) | `nl` | [🇳🇱 Netherlands](markdown/wallpaper-list-nl.md) | 
| `no` | [🇳🇴 Norway](markdown/wallpaper-list-no.md) | `pl` | [🇵🇱 Poland](markdown/wallpaper-list-pl.md) | `pt` | [🇵🇹 Portugal](markdown/wallpaper-list-pt.md) | 
| `ru` | [🇷🇺 Russia](markdown/wallpaper-list-ru.md) | `se` | [🇸🇪 Sweden](markdown/wallpaper-list-se.md) | `sg` | [🇸🇬 Singapore](markdown/wallpaper-list-sg.md) | 
| `th` | [🇹🇭 Thailand](markdown/wallpaper-list-th.md) | `tr` | [🇹🇷 Turkey](markdown/wallpaper-list-tr.md) | `tw` | [🇹🇼 Taiwan](markdown/wallpaper-list-tw.md) | 
| `ua` | [🇺🇦 Ukraine](markdown/wallpaper-list-ua.md) | `us` | [🇺🇸 United States](markdown/wallpaper-list-us.md) | `vn` | [🇻🇳 Vietnam](markdown/wallpaper-list-vn.md) | 
| `za` | [🇿🇦 South Africa](markdown/wallpaper-list-za.md) |  |  |
## 🛠️ Local Usage

### Requirements
- Python 3.7+
- `requests` library

### Install Dependencies
```bash
pip install requests
```

### Manual Execution

```bash
# 1. Crawl wallpaper data
python crawl/bing_data.py

# 2. Download wallpaper images
python crawl/download_wallpapers_action.py

# 3. Generate Markdown documents
python crawl/generate_markdown.py

# 4. Generate README documents
python crawl/generate_readme.py
```

### Image Deduplication Tool
```bash
# Clean duplicate image files
python crawl/deduplicate_images.py
```

## 📋 Generated Document Features

Each generated Markdown document includes:

### 🎯 Today's Wallpaper
- High-definition wallpaper preview
- Detailed description and copyright information
- Click to view details page link

### 📅 Recent 30 Days
- 3-column responsive grid layout
- Thumbnail and basic information for each wallpaper
- Formatted date display

### 🗃️ Archive Navigation
- Month navigation grouped by year
- Current month highlighting
- Beautiful button-style design

### 🌐 Multilingual Support
- Automatically selects interface language based on country
- Supports English, Chinese, German, French, Japanese, etc.
- Extensible internationalization framework

## 🔧 Configuration

### GitHub Actions Configuration
Workflow configuration file: `.github/workflows/python-app.yml`

```yaml
name: Generate Bing Wallpaper Json Auto
on:
  schedule:
    - cron: '1 23 * * *'  # Execute daily at 23:01 UTC
  workflow_dispatch:      # Support manual trigger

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

### Data Format
Each wallpaper data item contains the following fields:
- `startdate` / `enddate`: Start and end dates of the wallpaper
- `url` / `urlbase`: URL information of the wallpaper
- `copyright`: Copyright information
- `title`: Wallpaper title
- `md5`: MD5 hash value of the image file (added after download)
- `MediaContent`: Detailed media content information

## 🎨 Featured Capabilities

### Smart Download Management
- ✅ **Incremental Download**: Only downloads new wallpapers without `md5` field
- ✅ **Auto Deduplication**: Avoids duplicate images based on MD5 hash
- ✅ **Error Handling**: Graceful handling of network exceptions without interrupting the process
- ✅ **Detailed Logging**: Provides clear processing progress and result statistics

### Document Generation Optimization
- ✅ **Responsive Design**: Adapts to desktop and mobile devices
- ✅ **SEO Friendly**: Structured titles and metadata
- ✅ **Fast Loading**: Optimized image links and layout
- ✅ **User Experience**: Intuitive navigation and browsing experience

### Automated Operations
- ✅ **Scheduled Execution**: Daily automatic updates without manual intervention
- ✅ **Error Monitoring**: GitHub Actions provides execution status monitoring
- ✅ **Version Control**: All changes have complete Git history records
- ✅ **Scalability**: Easy to add new countries and features

## 📈 Project Statistics

- **Supported Countries**: 34+ countries and regions
- **Data Format**: JSON/JSONC structured storage
- **Image Quality**: UHD ultra-high-definition (usually 3840x2160 or higher)
- **Update Frequency**: Daily automatic updates
- **Document Format**: Markdown, perfectly compatible with GitHub

## 🤝 Contributing

Welcome to submit Issues and Pull Requests to improve this project!

## 📄 License

This project is for learning and research purposes only. All wallpaper copyrights belong to Microsoft Bing and the respective photographers/copyright owners.

---

*Last Updated: August 2025*

## 🌍 Country Wallpaper Links

Click the links below to view wallpaper for each country:

| [🇦🇷 Argentina](https://bing.codexun.com/ar) | [🇦🇺 Australia](https://bing.codexun.com/au) | [🇧🇷 Brazil](https://bing.codexun.com/br) | [🇨🇦 Canada](https://bing.codexun.com/ca) | [🇨🇳 China](https://bing.codexun.com/cn) | 
|:---:|:---:|:---:|:---:|:---:|
| [🇨🇿 Czech Republic](https://bing.codexun.com/cz) | [🇩🇪 Germany](https://bing.codexun.com/de) | [🇩🇰 Denmark](https://bing.codexun.com/dk) | [🇪🇸 Spain](https://bing.codexun.com/es) | [🇫🇮 Finland](https://bing.codexun.com/fi) | 
| [🇫🇷 France](https://bing.codexun.com/fr) | [🇬🇧 United Kingdom](https://bing.codexun.com/gb) | [🇬🇷 Greece](https://bing.codexun.com/gr) | [🇭🇰 Hong Kong](https://bing.codexun.com/hk) | [🇮🇩 Indonesia](https://bing.codexun.com/id) | 
| [🇮🇳 India](https://bing.codexun.com/in) | [🇮🇹 Italy](https://bing.codexun.com/it) | [🇯🇵 Japan](https://bing.codexun.com/jp) | [🇰🇷 South Korea](https://bing.codexun.com/kr) | [🇲🇾 Malaysia](https://bing.codexun.com/my) | 
| [🇳🇱 Netherlands](https://bing.codexun.com/nl) | [🇳🇴 Norway](https://bing.codexun.com/no) | [🇵🇱 Poland](https://bing.codexun.com/pl) | [🇵🇹 Portugal](https://bing.codexun.com/pt) | [🇷🇺 Russia](https://bing.codexun.com/ru) | 
| [🇸🇪 Sweden](https://bing.codexun.com/se) | [🇸🇬 Singapore](https://bing.codexun.com/sg) | [🇹🇭 Thailand](https://bing.codexun.com/th) | [🇹🇷 Turkey](https://bing.codexun.com/tr) | [🇹🇼 Taiwan](https://bing.codexun.com/tw) | 
| [🇺🇦 Ukraine](https://bing.codexun.com/ua) | [🇺🇸 United States](https://bing.codexun.com/us) | [🇻🇳 Vietnam](https://bing.codexun.com/vn) | [🇿🇦 South Africa](https://bing.codexun.com/za) |  | 


## Today's Wallpaper

[![New Year naps](https://www.bing.com/th?id=OHR.TreeLions_EN-US3182095366_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20270102)

**New Year naps**

Lions may rule the savanna, but even these big cats need some time to rest and recharge. Although most of their time is spent on the ground, lions in Serengeti National Park are also capable climbers. Whether they're seeking refuge from biting insects, gaining a vantage point to watch prey, or trading their roars for snores like the pride in today's image, lions are often seen in treetops across the Serengeti. Tourists have seen up to 12 lions resting together in a single acacia tree. If your New Year's Day looks similarly laid-back, consider yourself in good company. Sometimes the best way to start fresh is to slow down, get comfortable, and recharge for whatever adventures the new year brings.

*© Photoservice/Getty Images Plus (Bing United States)*

---

## Recent 30 Days

| | | |
|:---:|:---:|:---:|
| [![New Year naps](https://www.bing.com/th?id=OHR.TreeLions_EN-US3182095366_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20270102) | [![Goodbye 2026!](https://www.bing.com/th?id=OHR.LondonNYE_EN-US8154555850_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20270101) | [![A fortress in the sky](https://www.bing.com/th?id=OHR.CastleCalascio_EN-US8069987053_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261231) | 
| **[New Year naps](https://bing.codexun.com/us/detail/20270102)**<br>Lions resting in a tree, Serengeti National Park, Tanzania<br>*2027-01-02* | **[Goodbye 2026!](https://bing.codexun.com/us/detail/20270101)**<br>Big Ben at midnight on New Year's Eve, London, England<br>*2027-01-01* | **[A fortress in the sky](https://bing.codexun.com/us/detail/20261231)**<br>Rocca Calascio castle, Abruzzo, Italy<br>*2026-12-31* | 
| [![A taste of the Chocolate Hills](https://www.bing.com/th?id=OHR.BoholHills_EN-US7945485029_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261230) | [![Carved in sandstone](https://www.bing.com/th?id=OHR.GwaliorTemple_EN-US3688152393_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261229) | [![Where icebergs are born](https://www.bing.com/th?id=OHR.GreenlandAurora_EN-US2568210084_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261228) | 
| **[A taste of the Chocolate Hills](https://bing.codexun.com/us/detail/20261230)**<br>Chocolate Hills in Bohol, Philippines<br>*2026-12-30* | **[Carved in sandstone](https://bing.codexun.com/us/detail/20261229)**<br>Sas Bahu Temple, Gwalior Fort, Madhya Pradesh, India<br>*2026-12-29* | **[Where icebergs are born](https://bing.codexun.com/us/detail/20261228)**<br>Aurora borealis over Ilulissat, Greenland<br>*2026-12-28* | 
| [![A breath of fresh air](https://www.bing.com/th?id=OHR.DerbyshireSnow_EN-US7703222038_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261227) | [![Happy holidays!](https://www.bing.com/th?id=OHR.LittleReindeer_EN-US1060802126_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261226) | [!['Twas the night before Christmas](https://www.bing.com/th?id=OHR.SantaStockings_EN-US6378140542_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261225) | 
| **[A breath of fresh air](https://bing.codexun.com/us/detail/20261227)**<br>Peak District National Park, Derbyshire, England<br>*2026-12-27* | **[Happy holidays!](https://bing.codexun.com/us/detail/20261226)**<br>Reindeer in winter, Lapland, Finland<br>*2026-12-26* | **['Twas the night before Christmas](https://bing.codexun.com/us/detail/20261225)**<br>Snow globes at a Christmas market in Salzburg, Austria<br>*2026-12-25* | 
| [![Wrapped in lights](https://www.bing.com/th?id=OHR.EdinburghHoliday_EN-US6050853867_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261224) | [![A nub of holiday magic](https://www.bing.com/th?id=OHR.HolidayNeddick_EN-US2663088849_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261223) | [![Golden light on the longest night](https://www.bing.com/th?id=OHR.KunmingSolstice_EN-US5747347508_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261222) | 
| **[Wrapped in lights](https://bing.codexun.com/us/detail/20261224)**<br>The Dome restaurant in Edinburgh, Scotland<br>*2026-12-24* | **[A nub of holiday magic](https://bing.codexun.com/us/detail/20261223)**<br>Holiday lights on Cape Neddick Light in York, Maine<br>*2026-12-23* | **[Golden light on the longest night](https://bing.codexun.com/us/detail/20261222)**<br>The Seventeen-Arch Bridge over Kunming Lake in Beijing Summer Palace, China<br>*2026-12-22* | 
| [![Warming up the polar night](https://www.bing.com/th?id=OHR.Hamnoy_EN-US3177203529_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261221) | [![A black and white winter](https://www.bing.com/th?id=OHR.Ailuropoda_EN-US5507875214_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261220) | [![The glow of inspiration](https://www.bing.com/th?id=OHR.PortoVenere_EN-US4168711770_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261219) | 
| **[Warming up the polar night](https://bing.codexun.com/us/detail/20261221)**<br>Aurora borealis over Hamnøy in Norway<br>*2026-12-21* | **[A black and white winter](https://bing.codexun.com/us/detail/20261220)**<br>Two giant pandas climbing a tree, Sichuan, China<br>*2026-12-20* | **[The glow of inspiration](https://bing.codexun.com/us/detail/20261219)**<br>Porto Venere, La Spezia, Italy<br>*2026-12-19* | 
| [![Taking the scenic route](https://www.bing.com/th?id=OHR.TadamiLineTrain_EN-US7961115982_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261218) | [![Snow and alpenglow](https://www.bing.com/th?id=OHR.Pokljuka_EN-US7749486814_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261217) | [![Aglow in the Black Forest](https://www.bing.com/th?id=OHR.BlackForest_EN-US3776423690_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261216) | 
| **[Taking the scenic route](https://bing.codexun.com/us/detail/20261218)**<br>First Tadami River Bridge, Fukushima Prefecture, Japan<br>*2026-12-18* | **[Snow and alpenglow](https://bing.codexun.com/us/detail/20261217)**<br>Spruce forest and mountains at sunrise, Pokljuka, Slovenia<br>*2026-12-17* | **[Aglow in the Black Forest](https://bing.codexun.com/us/detail/20261216)**<br>Christmas market in the Ravenna Gorge, Black Forest, Germany<br>*2026-12-16* | 
| [![Birdwatchers assemble!](https://www.bing.com/th?id=OHR.CarduelisFlammea_EN-US3173535785_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261215) | [![Small but sturdy](https://www.bing.com/th?id=OHR.FourGait_EN-US3037551528_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261214) | [![Hailing a holiday favorite](https://www.bing.com/th?id=OHR.PoinsettiaSparkle_EN-US2807284454_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261213) | 
| **[Birdwatchers assemble!](https://bing.codexun.com/us/detail/20261215)**<br>Common redpoll perched in alder during a snowstorm in New York<br>*2026-12-15* | **[Small but sturdy](https://bing.codexun.com/us/detail/20261214)**<br>Icelandic horses at sunset<br>*2026-12-14* | **[Hailing a holiday favorite](https://bing.codexun.com/us/detail/20261213)**<br>Poinsettia plant<br>*2026-12-13* | 
| [![Celebrating nature's giants](https://www.bing.com/th?id=OHR.ChoptaTrek_EN-US2628208207_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261212) | [![Breath of the wild](https://www.bing.com/th?id=OHR.CheshireDeer_EN-US3821670690_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261211) | [![The golden glow of history](https://www.bing.com/th?id=OHR.TempleApollo_EN-US8056177686_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261210) | 
| **[Celebrating nature's giants](https://bing.codexun.com/us/detail/20261212)**<br>Panoramic view of Himalayan peaks from Chopta, Uttarakhand, India<br>*2026-12-12* | **[Breath of the wild](https://bing.codexun.com/us/detail/20261211)**<br>Fallow deer at dawn, Cheshire, England<br>*2026-12-11* | **[The golden glow of history](https://bing.codexun.com/us/detail/20261210)**<br>Temple of Apollo in Side, Antalya, Türkiye<br>*2026-12-10* | 
| [![Dance of the Northern Lights](https://www.bing.com/th?id=OHR.LaplandTree_EN-US7910101091_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261209) | [![A day of infamy](https://www.bing.com/th?id=OHR.PearlHarborFlag_EN-US7679981157_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261208) | [![Storybook panorama](https://www.bing.com/th?id=OHR.BlueDanube_EN-US7561156212_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261207) | 
| **[Dance of the Northern Lights](https://bing.codexun.com/us/detail/20261209)**<br>Snow-covered forest under the Northern Lights, Levi, Lapland, Finland<br>*2026-12-09* | **[A day of infamy](https://bing.codexun.com/us/detail/20261208)**<br>American flag flying over the USS Arizona memorial, Pearl Harbor, Hawaii<br>*2026-12-08* | **[Storybook panorama](https://bing.codexun.com/us/detail/20261207)**<br>Fisherman's Bastion overlooking the Danube, Budapest, Hungary<br>*2026-12-07* | 
| [![Life along the water's edge](https://www.bing.com/th?id=OHR.SanibelMangroves_EN-US7417090778_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261206) | [![A lasting spot in the wild](https://www.bing.com/th?id=OHR.CheetahLove_EN-US7276134357_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261205) | [![Rooted in history](https://www.bing.com/th?id=OHR.FicasBenghalensis_EN-US7128870149_UHD.jpg&pid=hp&w=2560)](https://bing.codexun.com/us/detail/20261204) | 
| **[Life along the water's edge](https://bing.codexun.com/us/detail/20261206)**<br>Bowman's Beach Mangrove Canal, Sanibel Island, Florida<br>*2026-12-06* | **[A lasting spot in the wild](https://bing.codexun.com/us/detail/20261205)**<br>Cheetah female and cub, Samburu, Kenya<br>*2026-12-05* | **[Rooted in history](https://bing.codexun.com/us/detail/20261204)**<br>Indian banyan tree on arch ruin, Ranthambore National Park, India<br>*2026-12-04* | 


---

## Wallpaper Archive by Year

### 2027
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(80px, 1fr)); gap: 6px; margin: 12px 0;">
<a href="https://bing.codexun.com/us/archive/202701" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f3f4f6; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease; font-weight: 500;">202701</a>
</div>

### 2026
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(80px, 1fr)); gap: 6px; margin: 12px 0;">
<a href="https://bing.codexun.com/us/archive/202612" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202612</a>
<a href="https://bing.codexun.com/us/archive/202611" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202611</a>
<a href="https://bing.codexun.com/us/archive/202610" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202610</a>
<a href="https://bing.codexun.com/us/archive/202609" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202609</a>
<a href="https://bing.codexun.com/us/archive/202608" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202608</a>
<a href="https://bing.codexun.com/us/archive/202607" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202607</a>
<a href="https://bing.codexun.com/us/archive/202606" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202606</a>
<a href="https://bing.codexun.com/us/archive/202605" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202605</a>
<a href="https://bing.codexun.com/us/archive/202604" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202604</a>
<a href="https://bing.codexun.com/us/archive/202603" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202603</a>
<a href="https://bing.codexun.com/us/archive/202602" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202602</a>
<a href="https://bing.codexun.com/us/archive/202601" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202601</a>
</div>

### 2025
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(80px, 1fr)); gap: 6px; margin: 12px 0;">
<a href="https://bing.codexun.com/us/archive/202512" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202512</a>
<a href="https://bing.codexun.com/us/archive/202511" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202511</a>
<a href="https://bing.codexun.com/us/archive/202510" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202510</a>
<a href="https://bing.codexun.com/us/archive/202509" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202509</a>
<a href="https://bing.codexun.com/us/archive/202508" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202508</a>
<a href="https://bing.codexun.com/us/archive/202507" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202507</a>
<a href="https://bing.codexun.com/us/archive/202506" style="padding: 6px 12px; font-size: 14px; border-radius: 6px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); background-color: #f9fafb; color: #374151; text-decoration: none; text-align: center; transition: background-color 0.2s ease;">202506</a>
</div>



---