# 部署文档

本文档面向运维与开发人员，说明如何把「MD 编辑器」部署到生产环境并正确启用 PWA。文档以 **Apache** 为主，同时给出 Nginx、GitHub Pages、Docker 等常见方式的可用配置，以及 HTTPS、验证方法与故障排查。

---

## 1. 项目性质与运行要求

本项目是**纯静态前端应用**，不含任何后端服务与数据库，运行时只依赖静态文件：

- HTML / CSS / JavaScript
- 本地化的第三方库（`vendor/`）
- PWA 清单（`manifest.json`）与 Service Worker（`sw.js`）
- 应用图标（`icons/`）

因此任何能托管静态文件的服务器都可以部署。

### 1.1 环境要求

| 项目 | 要求 |
| --- | --- |
| Web 服务器 | Apache 2.4+ / Nginx / 任意静态托管 |
| 服务器操作系统 | Linux（Debian/Ubuntu、CentOS/RHEL 等）均可 |
| 客户端浏览器 | Chrome / Edge / Firefox / Safari 最新版 |
| HTTPS | **PWA 安装与 Service Worker 离线能力必须使用 HTTPS**（`localhost` 例外） |

### 1.2 为什么必须用 HTTPS / HTTP 服务

Service Worker 与 PWA 安装只在**安全上下文**中可用：

- `https://` 任意域名 ✅
- `http://localhost` 或 `http://127.0.0.1` ✅（仅本地开发）
- `http://` 普通域名 ❌（Service Worker 不会注册）
- 直接双击 `file://.../index.html` ❌

生产环境请务必配置 TLS，见第 4 节。

---

## 2. 需要部署的文件清单

```
online-markdown-editor/
├── index.html
├── style.css
├── app.js
├── manifest.json
├── sw.js
├── .htaccess              # Apache 专用；Nginx 忽略该文件
├── README.md
├── DEPLOY.md
├── icons/
│   ├── apple-touch-icon.png
│   ├── favicon-32.png
│   ├── icon-192.png
│   └── icon-512.png
└── vendor/
    ├── marked.umd.js
    ├── turndown.js
    └── purify.min.js
```

> 注意：`.htaccess` 是隐藏文件，使用 `cp`/`rsync` 时不要遗漏。所有依赖已本地化，运行时不访问任何外部 CDN，适合内网与离线环境。

---

## 3. 方式一：Apache 部署（推荐）

### 3.1 安装 Apache

**Debian / Ubuntu**

```bash
sudo apt update
sudo apt install -y apache2
```

**CentOS / RHEL / Rocky / AlmaLinux**

```bash
sudo dnf install -y httpd
sudo systemctl enable --now httpd
```

默认站点根目录：

- Debian/Ubuntu：`/var/www/html`
- CentOS/RHEL：`/var/www/html`

### 3.2 上传文件

推荐把项目部署为一个独立目录，便于后续升级：

```bash
sudo mkdir -p /var/www/html/md-editor
sudo cp -r online-markdown-editor/. /var/www/html/md-editor/
sudo chown -R www-data:www-data /var/www/html/md-editor   # Debian/Ubuntu
# CentOS/RHEL 使用：sudo chown -R apache:apache /var/www/html/md-editor
```

也可用 `rsync` 增量发布：

```bash
rsync -avz --delete online-markdown-editor/ user@server:/var/www/html/md-editor/
```

或直接用服务器上的 git 拉取：

```bash
cd /var/www/html
sudo git clone https://github.com/nigcat11/online-markdown-editor.git md-editor
```

### 3.3 启用必要模块

`.htaccess` 中用到了 `mod_rewrite`、`mod_headers`、`mod_deflate`、`mod_expires`、`mod_mime` 等模块。**未启用对应模块时会导致 500 错误**，请先启用：

**Debian / Ubuntu**

```bash
sudo a2enmod rewrite headers deflate expires mime ssl
sudo systemctl restart apache2
```

**CentOS / RHEL**

`httpd.conf` 中通常已加载所需模块。如缺失，取消对应 `LoadModule` 行的注释，然后：

```bash
sudo systemctl restart httpd
```

### 3.4 允许 .htaccess 生效（关键）

Apache 默认可能禁止 `.htaccess` 覆盖配置，导致优化与安全头不生效。需要为部署目录设置 `AllowOverride`。

**Debian / Ubuntu**：编辑站点配置，例如 `/etc/apache2/sites-available/000-default.conf` 或自定义站点配置：

```apache
<Directory /var/www/html/md-editor>
    Options -Indexes +FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
```

**CentOS / RHEL**：编辑 `/etc/httpd/conf/httpd.conf`：

```apache
<Directory "/var/www/html/md-editor">
    Options -Indexes +FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
```

> 如果无法使用 `AllowOverride All`，可改为`AllowOverride Limit Options Indexes FileInfo` 等最小集合；但最省事且与本项目 `.htaccess` 兼容的是 `All`。

### 3.5 虚拟主机配置示例

#### HTTP（80）

```apache
<VirtualHost *:80>
    ServerName md.example.com
    DocumentRoot /var/www/html/md-editor

    <Directory /var/www/html/md-editor>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog  ${APACHE_LOG_DIR}/md-editor-error.log
    CustomLog ${APACHE_LOG_DIR}/md-editor-access.log combined
</VirtualHost>
```

> 若使用 HTTPS，建议将 80 端口仅用于跳转到 443（`.htaccess` 中也已包含强制跳转规则）。

#### HTTPS（443）

```apache
<VirtualHost *:443>
    ServerName md.example.com
    DocumentRoot /var/www/html/md-editor

    SSLEngine on
    SSLCertificateFile      /etc/letsencrypt/live/md.example.com/fullchain.pem
    SSLCertificateKeyFile   /etc/letsencrypt/live/md.example.com/privkey.pem

    <Directory /var/www/html/md-editor>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog  ${APACHE_LOG_DIR}/md-editor-ssl-error.log
    CustomLog ${APACHE_LOG_DIR}/md-editor-ssl-access.log combined
</VirtualHost>
```

启用站点并重载：

```bash
sudo a2ensite md-editor.conf       # Debian/Ubuntu
sudo apachectl configtest
sudo systemctl reload apache2      # 或 httpd
```

### 3.6 `.htaccess` 配置说明

仓库根目录的 `.htaccess` 已针对本项目做好配置，逐段说明如下：

| 配置 | 作用 |
| --- | --- |
| `DirectoryIndex index.html` | 访问目录时默认加载首页 |
| `Options -Indexes +FollowSymLinks` | 关闭目录列表，允许跟随符号链接 |
| `AddType text/markdown .md .markdown` | 让 `.md` 文件以正确 MIME 提供（非必需） |
| `AddType application/manifest+json .webmanifest` | PWA 清单 MIME（可选） |
| `AddDefaultCharset UTF-8` | 统一字符编码，避免中文乱码 |
| `mod_deflate` 段 | 对 HTML/CSS/JS/JSON 等启用 Gzip 压缩 |
| `mod_expires` 段 | 静态资源长缓存；HTML / manifest 不缓存 |
| `mod_headers` 段 | `sw.js`、`index.html`、`manifest.json` 设置 `no-cache`，保证更新生效；并设置安全响应头 |
| `mod_rewrite` 段 | 将 HTTP 强制 301 跳转到 HTTPS |
| `ErrorDocument 404 /index.html` | 404 回落到首页（单页应用可选） |

**子目录部署重要提示**：若部署在 `https://example.com/md/` 这样的子目录，请把最后一行改为：

```apache
ErrorDocument 404 /md/index.html
```

应用的资源引用、`manifest.json` 与 `sw.js` 注册均使用相对路径，因此放在子目录下无需修改代码。

### 3.7 部署后验证

```bash
# 首页与关键资源应返回 200
curl -I https://md.example.com/
curl -I https://md.example.com/app.js
curl -I https://md.example.com/sw.js
curl -I https://md.example.com/manifest.json

# 确认 PWA 清单可访问且为 JSON
curl -s https://md.example.com/manifest.json | head

# 确认 sw.js 未被缓存
curl -I https://md.example.com/sw.js | grep -i cache-control
# 期望包含: Cache-Control: no-cache, must-revalidate
```

浏览器中打开页面，按 F12 → **Application** 面板：

- `Manifest` 能正确解析，无红色错误；
- `Service Workers` 显示 `activated and is running`；
- `Cache Storage` 中出现 `md-editor-v1`；
- 地址栏出现「安装」图标，或点击页面右上角「安装」按钮。

---

## 4. HTTPS 证书（Let's Encrypt）

以 Certbot + Apache 为例：

```bash
sudo apt install -y certbot python3-certbot-apache
sudo certbot --apache -d md.example.com
```

Certbot 会自动修改 Apache 配置并申请证书。验证自动续期：

```bash
sudo certbot renew --dry-run
```

> 使用反向代理或云负载均衡时，请在代理层终止 TLS，并确保回源传递 `X-Forwarded-Proto: https`。`.htaccess` 中的强制跳转已考虑该请求头，避免循环跳转。

---

## 5. 方式二：Nginx 部署

Nginx 不支持 `.htaccess`，需把关键规则写入站点配置。示例：

```nginx
server {
    listen 80;
    server_name md.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name md.example.com;

    root /var/www/html/md-editor;
    index index.html;

    ssl_certificate     /etc/letsencrypt/live/md.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/md.example.com/privkey.pem;

    # 静态资源缓存
    location ~* \.(?:css|js|png|svg|woff2?)$ {
        expires 7d;
        add_header Cache-Control "public";
        try_files $uri =404;
    }

    # Service Worker / HTML / manifest 不缓存
    location = /sw.js {
        add_header Cache-Control "no-cache, must-revalidate";
        try_files $uri =404;
    }
    location = /index.html {
        add_header Cache-Control "no-cache, must-revalidate";
    }
    location = /manifest.json {
        add_header Cache-Control "no-cache, must-revalidate";
        default_type application/manifest+json;
    }

    # Gzip
    gzip on;
    gzip_types text/html text/css application/javascript application/json image/svg+xml;

    # 安全头
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

重载：

```bash
sudo nginx -t && sudo systemctl reload nginx
```

---

## 6. 方式三：GitHub Pages

适合演示与公开分享，自带 HTTPS，可直接满足 PWA 要求。

1. 进入仓库 **Settings → Pages**；
2. **Source** 选择 `Deploy from a branch`；
3. 分支选择 `main`，目录选择 `/ (root)`；
4. 保存后等待构建，访问 `https://nigcat11.github.io/online-markdown-editor/`。

由于项目全部使用相对路径，部署在仓库子路径下可以正常工作。

> 如需自定义域名，在 Pages 设置中填写域名，并在域名服务商处配置 CNAME。

---

## 7. 方式四：Docker 部署

使用官方 `httpd` 镜像，并确保 `AllowOverride All`。示例 `Dockerfile`：

```dockerfile
FROM httpd:2.4

COPY . /usr/local/apache2/htdocs/

# 允许 .htaccess 生效并启用必要模块
RUN sed -i \
    -e 's/AllowOverride None/AllowOverride All/' \
    -e 's/#LoadModule rewrite_module/LoadModule rewrite_module/' \
    -e 's/#LoadModule headers_module/LoadModule headers_module/' \
    -e 's/#LoadModule deflate_module/LoadModule deflate_module/' \
    -e 's/#LoadModule expires_module/LoadModule expires_module/' \
    /usr/local/apache2/conf/httpd.conf

EXPOSE 80
```

构建并运行：

```bash
docker build -t md-editor .
docker run -d --name md-editor -p 8080:80 md-editor
```

访问 `http://localhost:8080`（本地可由 Service Worker 正常工作；对外提供服务仍需在容器前配置 HTTPS）。

---

## 8. PWA 部署要点

### 8.1 生效条件

- 必须通过 **HTTPS** 或 **localhost** 访问；
- `manifest.json` 与 `sw.js` 能被正常访问（200，且 MIME 正确）；
- Service Worker 注册成功且处于 `activated` 状态。

### 8.2 文件与作用域

- `sw.js` 注册代码在 `app.js` 中，使用相对路径 `sw.js`；
- Service Worker 的作用域为其所在目录，因此放在根目录即可覆盖全站；
- 部署到子目录时，`manifest.json` 的 `start_url` / `scope` 为 `./`，会自动限定在子目录内，无需修改。

### 8.3 更新与缓存

`sw.js` 中定义了 `CACHE_NAME = 'md-editor-v1'`。发布新版本时：

1. 修改 `CACHE_NAME`（例如 `md-editor-v2`），触发旧缓存清理；
2. 保持 `.htaccess` / Nginx 对 `sw.js` 的 `no-cache` 设置；
3. 用户下次访问会自动获取新 Service Worker 并更新缓存。

验证缓存版本：

```bash
grep CACHE_NAME sw.js
```

### 8.4 安装体验

- Chrome/Edge：地址栏出现安装图标，或点击页面右上角「安装」按钮；
- Android Chrome：菜单 →「安装应用」/「添加到主屏幕」；
- iOS Safari：分享菜单 →「添加到主屏幕」（iOS 不支持 `beforeinstallprompt`，按钮不会出现，但可手动添加）。

---

## 9. 常见问题排查

### 9.1 访问出现 500 Internal Server Error

通常是 `.htaccess` 使用了**未启用模块**的指令。启用第 3.3 节列出的模块；若无法启用，可临时注释 `.htaccess` 中对应的 `<IfModule>` 段。

### 9.2 出现 403 Forbidden

- 检查目录与文件权限（Web 用户需可读，目录需可执行/进入）；
- 确认 `Options -Indexes` 未导致目录列表被误判；
- 确认 `DirectoryIndex index.html` 生效。

### 9.3 `.htaccess` 不生效

`AllowOverride` 仍为 `None`。按第 3.4 节改为 `All` 并重启/重载 Apache。

### 9.4 JS/CSS 加载失败或 MIME 报错

确认 `mod_mime` 已启用，且静态资源以正确 `Content-Type` 返回。Nginx 需确认 `types` 配置包含 `text/css`、`application/javascript`。

### 9.5 Service Worker 未注册

- 是否使用 `https://` 或 `localhost`？
- `sw.js` 是否可访问（`curl -I` 返回 200）？
- 浏览器 Console 是否有 `SecurityError` / `TypeError`？
- 是否处于隐私模式或浏览器策略禁用？

DevTools → Application → Service Workers 可看到失败原因；点击 **Unregister** 后可重新注册。

### 9.6 「安装」按钮不显示

- 页面未运行在 HTTPS/localhost；
- 浏览器不满足可安装条件（缺少图标尺寸、manifest 解析失败等）；
- 已经安装过，或本次会话已关闭安装提示；
- iOS Safari 不触发 `beforeinstallprompt`，请使用手动「添加到主屏幕」。

### 9.7 修改后页面仍是旧版本

- 浏览器缓存了旧资源：强制刷新（Ctrl/Cmd+Shift+R）；
- 发布新版本时未更新 `CACHE_NAME`；
- `sw.js` / `index.html` 的 `Cache-Control` 未设置 `no-cache`。

### 9.8 子目录部署后出现样式丢失或跳转错误

- 确认访问路径以 `/` 结尾（如 `/md/`）；
- 修改 `.htaccess` 的 `ErrorDocument 404` 为子目录路径；
- 不要使用 `<base href="/">` 这类绝对根路径设置。

---

## 10. 升级与回滚

### 升级

```bash
cd /var/www/html/md-editor
sudo git pull origin main
# 或使用 rsync 覆盖发布
```

发布后如涉及资源变更，请按第 8.3 节更新 `CACHE_NAME` 以便客户端刷新缓存。

### 回滚

```bash
cd /var/www/html/md-editor
sudo git log --oneline -5
sudo git checkout <commit-id>
```

回滚后同样建议更新 `CACHE_NAME`，避免客户端继续使用旧缓存。

---

## 11. 安全建议

- 生产环境强制 HTTPS，避免混合内容；
- 不要将 Git Token、证书私钥等敏感信息提交到仓库；
- 仅暴露静态站点所需端口，关闭目录列表；
- 保持 Apache/Nginx 与 OpenSSL 更新到受支持版本；
- 若在共享环境部署，遵循最小权限原则配置目录权限；
- 本应用的数据保存在浏览器 `localStorage`，服务器不存储用户文档，天然降低数据泄露面。

---

## 12. 附：完整 Apache 站点配置样例

```apache
<VirtualHost *:80>
    ServerName md.example.com
    DocumentRoot /var/www/html/md-editor
    RewriteEngine On
    RewriteCond %{HTTPS} off
    RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
</VirtualHost>

<VirtualHost *:443>
    ServerName md.example.com
    DocumentRoot /var/www/html/md-editor

    SSLEngine on
    SSLCertificateFile    /etc/letsencrypt/live/md.example.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/md.example.com/privkey.pem

    <Directory /var/www/html/md-editor>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog  ${APACHE_LOG_DIR}/md-editor-error.log
    CustomLog ${APACHE_LOG_DIR}/md-editor-access.log combined
</VirtualHost>
```

部署完成后，建议按第 3.7 节与第 8 节逐项验证，确认页面、Service Worker、离线缓存与 PWA 安装均正常。