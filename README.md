# image-host

English | [简体中文](README.zh-CN.md)

[![GitHub repo size](https://img.shields.io/github/repo-size/tylvn/image-host)](https://github.com/tylvn/image-host)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![jsDelivr hits](https://data.jsdelivr.com/v1/package/gh/tylvn/image-host/badge)](https://www.jsdelivr.com/package/gh/tylvn/image-host)

> A personal image host built on GitHub and jsDelivr CDN for [tylvn/image-host](https://github.com/tylvn/image-host).
> Optimized WebP images in `picgo/` are served externally, while high-quality originals are preserved in `archive/`.

## Repository Layout

```text
image-host/
├── picgo/                       # Public image links (WebP uploaded via PicGo)
│   └── YYYY/MM/DD/              # Grouped by upload date, e.g. 2022/03/31/
│       └── YYYY-MM-DD-HH-MM-SS.webp
├── archive/                     # Original high-quality files (grouped by year/month)
│   └── YYYY/MM/
│       └── YYYY-MM-DD-HH-MM-SS.png|jpg|jpeg
├── LICENSE                      # MIT license
├── README.md                    # English documentation
├── README.zh-CN.md              # Chinese documentation
└── .gitignore                   # Ignores local editor and system files
```

Files in `picgo/` and `archive/` correspond one-to-one by filename stem:

- Original: `archive/2022/03/2022-03-31-16-02-59.png`
- WebP: `picgo/2022/03/31/2022-03-31-16-02-59.webp`

## Usage

### jsDelivr CDN (recommended — fast and cached worldwide)

```markdown
![Image description](https://cdn.jsdelivr.net/gh/tylvn/image-host@main/picgo/2022/03/31/2022-03-31-16-02-59.webp)
```

Example:

![Example image](https://cdn.jsdelivr.net/gh/tylvn/image-host@main/picgo/2022/03/31/2022-03-31-16-02-59.webp)

### GitHub Raw URL

```markdown
![Image description](https://raw.githubusercontent.com/tylvn/image-host/main/picgo/2022/03/31/2022-03-31-16-02-59.webp)
```

> **Caching note**: jsDelivr caches requested files. To avoid stale images in existing blog posts or documents, **never overwrite an existing filename** — upload under a new name instead. To pin a fixed version, replace `@main` with a release tag (e.g. `@v1.0.0`).

## Image Conventions

| Item | Convention |
| --- | --- |
| Filename | `YYYY-MM-DD-HH-MM-SS` (24-hour timestamp), lowercase letters, digits and hyphens only; no spaces or non-ASCII characters |
| Served format | WebP preferred; keep individual files under ~2 MB |
| Archive format | PNG / JPEG / JPG originals in `archive/YYYY/MM/` for recompression or backup |
| Directory layout | `picgo/YYYY/MM/DD/` and `archive/YYYY/MM/`, matching the date in the filename |
| Size limits | Follow GitHub guidance: max 100 MB per file, max 1 GB per repository |
| Vector graphics | SVG icons can be placed in a dedicated directory if needed; this repository currently hosts raster images |

## PicGo Setup

When using the PicGo GitHub uploader plugin, configure:

| Setting | Value |
| --- | --- |
| Repository | `tylvn/image-host` |
| Branch | `main` |
| Path | `picgo/{year}/{month}/{day}` |
| Custom domain | `https://cdn.jsdelivr.net/gh/tylvn/image-host@main` |
| Filename | Timestamp style matching `YYYY-MM-DD-HH-MM-SS` |

Convert images to WebP (quality 80–85) before uploading to reduce size while keeping visual quality, and archive the original in `archive/YYYY/MM/`.

## How to Add Images

1. Clone the repository: `git clone https://github.com/tylvn/image-host.git`
2. Archive the original under `archive/YYYY/MM/` and place the converted WebP under `picgo/YYYY/MM/DD/`
3. Update this README if any new convention or note is needed
4. Commit and push: `git add . && git commit -m "Add images YYYY-MM-DD" && git push origin main`
5. Copy the jsDelivr URL into your blog or documentation

> Do not commit local editor histories (`.history/`), editor settings (`.vscode/`), or OS thumbnails; these are excluded by `.gitignore`.

## License

[MIT](LICENSE) © tylvn
