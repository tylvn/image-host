# image-host

[English](README.md) | 简体中文

[![GitHub repo size](https://img.shields.io/github/repo-size/tylvn/image-host)](https://github.com/tylvn/image-host)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![jsDelivr hits](https://data.jsdelivr.com/v1/package/gh/tylvn/image-host/badge)](https://www.jsdelivr.com/package/gh/tylvn/image-host)

> 基于 GitHub + jsDelivr 的图床仓库，用于集中存储和管理 [tylvn/image-host](https://github.com/tylvn/image-host) 的图片资源。
> 对外提供访问的是 `picgo/` 中的 WebP 图片，`archive/` 保留对应的原始高质量文件。

## 目录结构

```text
image-host/
├── picgo/                       # 对外引用目录（PicGo 上传的 WebP 图片）
│   └── YYYY/MM/DD/              # 按上传日期分层，如 2022/03/31/
│       └── YYYY-MM-DD-HH-MM-SS.webp
├── archive/                     # 原图归档目录（高质量源文件，按年月分层）
│   └── YYYY/MM/
│       └── YYYY-MM-DD-HH-MM-SS.png|jpg|jpeg
├── LICENSE                      # MIT 许可证
├── README.md                    # 使用说明
└── .gitignore                   # 忽略本地编辑器与系统文件
```

`picgo/` 与 `archive/` 中的文件按「文件名主干」一一对应，例如：

- 原图：`archive/2022/03/2022-03-31-16-02-59.png`
- WebP：`picgo/2022/03/31/2022-03-31-16-02-59.webp`

## 引用方式

### 推荐使用 jsDelivr CDN（国内访问更稳定、支持缓存）

```markdown
![图片描述](https://cdn.jsdelivr.net/gh/tylvn/image-host@main/picgo/2022/03/31/2022-03-31-16-02-59.webp)
```

示例：

![示例图片](https://cdn.jsdelivr.net/gh/tylvn/image-host@main/picgo/2022/03/31/2022-03-31-16-02-59.webp)

### 使用 GitHub Raw 直链

```markdown
![图片描述](https://raw.githubusercontent.com/tylvn/image-host/main/picgo/2022/03/31/2022-03-31-16-02-59.webp)
```

> **缓存提示**：jsDelivr 会缓存已请求的文件。为避免外部文档中的图片不更新，请**不要覆盖同名文件**，需要替换时请上传新的文件名；如需锁定版本，可将 `@main` 替换为仓库的 release 标签（如 `@v1.0.0`）。

## 图片规范

| 项目 | 约定 |
| --- | --- |
| 命名 | `YYYY-MM-DD-HH-MM-SS`（24 小时制时间戳），仅使用小写字母、数字与连字符，避免中文、空格和特殊字符 |
| 对外格式 | WebP（优先），单个文件建议控制在 2 MB 以内 |
| 归档格式 | PNG / JPEG / JPG 原图，保留在 `archive/YYYY/MM/`，用于重新压缩或备份 |
| 路径 | `picgo/YYYY/MM/DD/`、`archive/YYYY/MM/`，与文件时间戳中的日期保持一致 |
| 容量 | 遵循 GitHub 建议：单文件不超过 100 MB，仓库容量不超过 1 GB |
| 矢量图 | 如需存放 SVG 图标，可另行新增专用目录分类管理；当前仓库以位图为主 |

## PicGo 配置建议

使用 PicGo 的 GitHub 图床插件时，可按以下参数设置：

| 配置项 | 值 |
| --- | --- |
| 仓库名 | `tylvn/image-host` |
| 分支名 | `main` |
| 存储路径 | `picgo/{year}/{month}/{day}` |
| 自定义域名 | `https://cdn.jsdelivr.net/gh/tylvn/image-host@main` |
| 文件名 | 时间戳命名，与现有 `YYYY-MM-DD-HH-MM-SS` 风格一致 |

上传前建议先将图片转换为 WebP（质量 80–85），既减小体积又保持清晰度；原图请另行归档到 `archive/YYYY/MM/`。

## 更新流程

1. 克隆仓库：`git clone https://github.com/tylvn/image-host.git`
2. 将原图按 `archive/YYYY/MM/` 归档，转换后的 WebP 放入 `picgo/YYYY/MM/DD/`
3. 补充或更新本 README 中需要说明的变更（如有）
4. 提交并推送：`git add . && git commit -m "Add images YYYY-MM-DD" && git push origin main`
5. 复制 jsDelivr 链接到博客或文档中使用

> 请勿提交 `.history/`、`.vscode/`、系统缩略图等本地文件，这些已由 `.gitignore` 排除。

## 许可证

[MIT](LICENSE) © tylvn
