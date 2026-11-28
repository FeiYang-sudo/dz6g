# 仓库分工说明

本仓库把「对外网站」和「工程资料」彻底分开：**`site/` 是唯一对外的目录，其余目录都不对外发布。**

```
GitHub Pages 只发布 site/  →  https://feiyang-sudo.github.io/dz6g/
其余目录（forum/ db/ apache/ diary/）只作为代码归档，不进网站。
```

---

## 一、目录职责

| 目录 | 作用 | 对外可见 | 谁来改 |
|---|---|---|---|
| **`site/`** | 网站的全部页面与静态资源 | ✅ **是**（Pages 发布）| 日常改版都在这里 |
| `forum/` | Flarum 论坛的「自定义部分」：自制扩展、语言包、邮件模板、`composer.lock` | ❌ 否 | 改论坛功能时 |
| `db/` | 数据库**表结构**（无数据）| ❌ 否 | 论坛升级/重建时 |
| `apache/` | Apache 站点配置 + `php.ini` 备份 | ❌ 否 | 换服务器/复刻环境时 |
| `diary/` | 日记站生成脚本（不含日记内容）| ❌ 否 | 改日记排版时 |
| `.github/workflows/` | Pages 自动部署（`path: './site'`）| — | 改发布方式时 |

---

## 二、`site/` 内部结构

| 路径 | 内容 |
|---|---|
| `site/index.html` | 主页（含下架浮层，浮层代码由 `<!-- DZ6G-NOTICE-START/END -->` 包住）|
| `site/notice-overlay.html` | 下架浮层独立文件（复用 / 单独引用）|
| `site/tz.html` | 通知公告页 |
| `site/my.html` | 资料下载页 |
| `site/mail-anim-demo.html` + `dz6g-mail-anim.css` | 邮件界面动效演示 |
| `site/image/` | 校园图片、校徽、设施照 |
| `site/dl/` | App 下载页 + 两个安卓安装包 |
| `site/liuli-ui/` | 琉璃 UI 资源 |
| `site/moments/` | 校园墙存档（论坛关闭前导出的静态帖子）|
| `site/archive/` | 往期主页 v1 / v2 / v2.5 / v3 + 邮箱动画彩蛋 + 旧 sitemap |
| `site/docs/` | 早期方案遗留的独立通知页 |
| `site/.nojekyll` | 关闭 GitHub Pages 的 Jekyll 处理（必须保留）|

---

## 三、常见操作该动哪

| 想做的事 | 改哪里 |
|---|---|
| 改主页文案 / 排版 | `site/index.html` |
| 换下架公告内容 | `site/notice-overlay.html` **和** `site/index.html` 里的同名代码块（两处一致）|
| 加一张校园照片 | 放进 `site/image/`，在 `site/index.html` 引用 |
| 更新 App 安装包 | 替换 `site/dl/*.apk`，改 `site/dl/index.html` 里的版本号 |
| 加一版历史主页 | 放进 `site/archive/`，并在主页「往期回顾」加一个链接 |
| 改论坛扩展 | 改 `forum/extensions/`，需要时同步服务器 `/var/www/flarum` |
| 论坛重装 | 按 `forum/README.md` + `db/README.md` 来 |
| 换服务器 | 按 `apache/README.md` 复刻配置 |

---

## 四、绝对不进仓库的东西

| 内容 | 原因 | 位置 |
|---|---|---|
| 论坛数据库 `.sqlite` | 真实用户/帖子 | 服务器 `storage/`（本地备份 `/root/backup/forum-*/`）|
| `forum/config.php`、`.env` | 数据库凭据 / APP_KEY | 服务器 |
| `alipay_*.pem` | 支付私钥 | 服务器（已备份到 `/root/backup/`）|
| 日记页面 `index.html` | 私人内容 | 服务器 `/var/www/diary/` |
| 邮箱 / SSH / API 密钥 | 凭据 | 服务器，永不外传 |

---

## 五、发布流程

```
改文件 → push 到 main → GitHub Actions 触发 → 只上传 site/ → Pages 更新
                                              ↓
                              https://feiyang-sudo.github.io/dz6g/
```

> 线上主站 `dz6g.ccwu.cc` 已于 2026-11-28 停服，页面改为「已下架」公告并自动跳转到上面的镜像地址。
