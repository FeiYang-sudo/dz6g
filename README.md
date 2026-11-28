# 邓州市第六高级中学 · 官网

学生自制的学校网站（**已归档**）。原线上站点 `dz6g.ccwu.cc` 即将停止服务，本仓库作为**完整备份 + GitHub Pages 镜像**保留全部内容。

- 🌐 **镜像站**：[feiyang-sudo.github.io/dz6g](https://feiyang-sudo.github.io/dz6g/)
- 🏫 原线上站：`dz6g.ccwu.cc`（即将下架）
- 💬 联系：3624230684@qq.com

> 本仓库不含任何用户隐私数据、数据库内容或服务器凭据，见 [未包含的内容](#未包含的内容)。
>
> 📁 **各目录职责与常见操作** → [ARCHITECTURE.md](ARCHITECTURE.md)

---


## 备份与下架状态

> **本仓库是本站唯一保留的完整备份。**
> 2026-11-28 起，原服务器上的 `/var/www/dz6g` 目录已删除，线上站点 `dz6g.ccwu.cc` 只保留一个下架提示页。
> 全部 76 个文件的内容以本仓库为准。

| 项 | 状态 |
|---|---|
| 代码与页面 | ✅ 已在 GitHub（`main` 分支）|
| 论坛定制 | ✅ 已归档至 `forum/`（不含数据与凭据）|
| 校园墙帖子 | ✅ 已导出静态存档至 `moments/`（7 个主题）|
| 历史版本 | ✅ `archive/` 六个快照 |
| 数据库结构 | ✅ `db/schema.sqlite.sql`（无数据）|
| 私人日记 / 数据库内容 / 凭据 | ❌ 有意不备份，已在服务器删除 |

### 想恢复成完整站点

```bash
git clone git@github.com:FeiYang-sudo/dz6g.git /var/www/dz6g
mv /var/www/dz6g/site/* /var/www/dz6g/    # 站点内容在 site/ 下
# 按 apache/README.md 重新启用站点配置
```

## 页面

| 页面 | 路径 | 说明 |
|---|---|---|
| 主页 | `site/index.html` | 四屏滚动：学校概况 / 办学理念 / 师资管理 / 联系 |
| 通知公告 | `site/tz.html` | 公告列表 |
| 资料下载 | `site/my.html` | 下载入口 |
| **校园墙存档** | `site/moments/` | 论坛关闭前的帖子只读快照（7 主题 + 公告） |
| **往期回顾** | `site/archive/` | 历史版本主页（v1 初代 / v2 / v3 / 邮箱动画彩蛋） |
| App 下载 | `site/dl/` | 安卓客户端下载页 |
| 邮件动画 | `site/mail-anim-demo.html` | 邮件界面的动效演示 |
| 下架通知 | `site/docs/` | 早期方案遗留的独立通知页 |

主页上的「下架浮层」由 `notice-overlay.html` 注入（用 `<!-- DZ6G-NOTICE-START/END -->` 包裹，可整段移除）。

---

## 目录结构（按作用分类）

```
├── site/                    ← 网站本体（GitHub Pages 发布的就是这个目录）
│   ├── index.html             主页
│   ├── tz.html / my.html      通知公告 / 资料下载
│   ├── notice-overlay.html    下架浮层（独立文件，可整段移除）
│   ├── mail-anim-demo.html    邮件动效演示 + dz6g-mail-anim.css
│   ├── index.php robots.txt sitemap.xml .nojekyll
│   ├── image/                 校园图片、校徽、设施照（14 MB）
│   ├── dl/                    App 下载页 + 两个安装包（17 MB）
│   ├── liuli-ui/              琉璃 UI 资源
│   ├── moments/               校园墙存档（从论坛 SQLite 导出的静态页）
│   ├── archive/               往期主页 v1 / v2 / v2.5 / v3 + 邮箱动画 + 旧 sitemap
│   └── docs/                  独立的下架通知页
│
├── forum/                   ← Flarum 论坛的「自定义部分」
│   ├── README.md              重装步骤 + 已归档/未归档逐项清单
│   ├── composer.json/.lock    依赖清单（版本已锁定）
│   ├── extensions/            自制扩展：casdoor-oauth / flarum-zh-cn / fof-js-inject
│   ├── vendor-local/          中文语言包（官方包本地改装）
│   ├── email-templates/       改过的邮件模板
│   └── build-artifacts/       编译后的 forum.css / admin.css
│
├── db/                      ← 数据库结构（只有表结构，无数据）
├── apache/                  ← 服务器配置（站点 + PHP）与启用说明
├── diary/                   ← 日记生成脚本（页面产物含隐私，不入库）
└── .github/workflows/       ← Pages 部署（发布目录：./site）
```

> **为什么页面都在 `site/` 里**：GitHub Pages 只发布这一个目录，仓库根目录用来放文档、配置、论坛定制这类非公开内容，互不干扰。

---

## 技术栈

| 层 | 用什么 |
|---|---|
| 前端 | 纯静态 HTML + CSS + 原生 JS，无框架、无构建步骤 |
| 字体 | 系统字体栈（PingFang SC / Microsoft YaHei） |
| 论坛 | Flarum 2.x + SQLite + Casdoor 单点登录，挂在 `/board` |
| Web 服务器 | Apache 2.4 + PHP 8.3-FPM，通过 Cloudflare 隧道对外 |
| 部署 | GitHub Actions → GitHub Pages（`.github/workflows/static.yml`） |

---

## 本地预览

无需构建，直接打开即可（部分相对路径在 `file://` 下正常）：

```bash
# 方式一：直接开文件
open index.html

# 方式二：起个静态服务（推荐，路径行为与线上一致）
python3 -m http.server 8000
# → http://localhost:8000
```

## 部署

推送到 `main` 即自动发布到 GitHub Pages：

```
.github/workflows/static.yml
  → 上传 ./site 目录（path: './site'）
  → GitHub Pages 构建
```

> 想改发布范围，改 `.github/workflows/static.yml` 里的 `path` 即可。

---

## 未包含的内容

以下内容**有意不入库**（隐私或安全原因），都在原服务器上：

| 内容 | 原因 |
|---|---|
| `diary/index.html` | 私人日记内容 |
| `forum/config.php` | 含数据库账号密码 |
| `forum/vendor/` `forum/storage/` | 第三方依赖 + 上传附件 |
| 论坛数据库数据 | 真实用户、帖子、私信（只导出了表结构） |
| Casdoor `client_secret` | 在后台配置中 |
| 邮件与 SSH 凭据 | 从不入库 |

`.gitignore` 已永久排除上述路径。

---

## 历史

| 时期 | 内容 |
|---|---|
| 2026.07 | 初代主页（`archive/v1-初代主页.html`） |
| 2026.08 | 第二版（`archive/v2-上传版.html`） |
| 2026.09 | 三页改版 + 琉璃 UI + 邮件动画 + App 下载页 |
| 2026.11 | 校园墙存档、往期回顾、下架通知、论坛与配置归档 |

---

## 许可

页面内容（文字、图片）版权归原作者所有，仅用于学校展示；代码部分可自由参考。

**本项目不是学校官方页面**，由学生个人开发与维护。
