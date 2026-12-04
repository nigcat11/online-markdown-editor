# MD 编辑器 · 简约在线 Markdown

一款纯前端的简约在线 Markdown 编辑器：零后端、开箱即用，支持实时预览、双模式编辑、暗黑模式，并可作为 PWA 安装到桌面或手机离线使用。

## 功能特性

- **简约界面**：克制的留白与配色，专注写作本身。
- **实时预览**：左侧编辑、右侧即时渲染，支持拖动分隔条调整比例。
- **双模式编辑**：可在「Markdown 源码」与「所见即所得（富文本）」之间一键切换，内容实时同步。
- **格式工具栏**：标题、粗体、斜体、删除线、引用、列表、任务列表、代码、链接、图片、表格、分割线一键插入。
- **下载导出**：可导出为 `.md` 源文件或独立 `.html` 网页。
- **暗黑模式**：一键切换明暗主题，自动记忆偏好并跟随系统。
- **本地自动保存**：编辑内容自动存入浏览器 localStorage，刷新不丢失。
- **PWA 安装**：支持添加到主屏幕，离线可用。
- **打开文件**：可直接导入本地 `.md` / `.txt` 文件继续编辑。
- **响应式**：桌面端左右分屏，移动端自动上下堆叠。

## 目录结构

```
online-markdown-editor/
├── index.html          # 页面结构
├── style.css           # 样式（含明暗主题、响应式）
├── app.js              # 交互逻辑（编辑、预览、导出、PWA）
├── manifest.json       # PWA 应用清单
├── sw.js               # Service Worker（离线缓存）
├── .htaccess           # Apache 部署与优化配置
├── icons/              # 应用图标（192/512 等）
└── vendor/             # 本地化的第三方库
    ├── marked.umd.js   # Markdown 解析
    ├── turndown.js     # HTML → Markdown
    └── purify.min.js   # HTML 安全清洗
```

所有依赖均已本地化到 `vendor/`，运行时不依赖任何外部网络，便于内网/离线部署。

## Apache 部署

> 更完整的部署指南（含 Nginx、GitHub Pages、Docker、HTTPS 证书、PWA 验证与故障排查）请见 **[DEPLOY.md](DEPLOY.md)**。

### 1. 上传文件

将本项目目录内容上传到 Apache 的站点根目录（或任意子目录），例如：

```bash
# 部署到 DocumentRoot 根目录
sudo cp -r online-markdown-editor/* /var/www/html/
sudo cp online-markdown-editor/.htaccess /var/www/html/
```

### 2. 启用必要模块

```bash
sudo a2enmod rewrite headers deflate expires mime
sudo systemctl restart apache2      # Debian/Ubuntu
# 或
sudo systemctl restart httpd        # CentOS/RHEL
```

### 3. 允许 .htaccess 生效

编辑站点配置（如 `/etc/apache2/apache2.conf` 或对应 `sites-available/*.conf`），确保目录级配置允许覆盖：

```apache
<Directory /var/www/html>
    AllowOverride All
    Require all granted
</Directory>
```

### 4. 虚拟主机示例（部署到子目录 /md 时同样适用）

```apache
<VirtualHost *:443>
    ServerName md.example.com
    DocumentRoot /var/www/html/md-editor

    SSLEngine on
    SSLCertificateFile      /etc/ssl/certs/your.crt
    SSLCertificateKeyFile   /etc/ssl/private/your.key

    <Directory /var/www/html/md-editor>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

### 5. 关于 HTTPS（重要）

PWA 的「安装」和 Service Worker 离线能力要求页面运行在 **HTTPS** 或 **localhost** 下。
生产环境请务必配置 TLS；若使用反向代理已处理 HTTPS，可注释 `.htaccess` 中的强制跳转规则。

## 本地预览

由于 Service Worker 需要 HTTP 环境，请勿直接双击 `index.html`。使用任意静态服务器即可：

```bash
cd online-markdown-editor
python3 -m http.server 8080
# 浏览器访问 http://localhost:8080
```

## 使用说明

- 顶部左侧切换**视图**（仅编辑 / 分屏 / 仅预览）。
- 点击「源码 / 富文本」切换**编辑模式**。
- 右上角月亮/太阳图标切换**主题**，下载按钮导出 `.md` / `.html`。
- 支持快捷键：`Ctrl/⌘ + B` 粗体、`Ctrl/⌘ + I` 斜体、`Ctrl/⌘ + K` 链接、`Ctrl/⌘ + S` 下载 Markdown。

## 浏览器兼容

推荐使用最新版 Chrome、Edge、Firefox、Safari。富文本模式基于 `contenteditable` 与 `execCommand`，在主流现代浏览器中均可正常工作。
