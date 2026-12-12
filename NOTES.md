# Cloudflare Pages 部署笔记

个人备忘：把静态站点部署到 Cloudflare Pages 的常用步骤与排障清单。不记录任何真实密钥、令牌或账号信息。

## 部署步骤

1. 准备仓库：站点源码放进 Git 仓库，确认本地能构建出静态产物（如 `dist/`、`build/` 或 `public/`）。
2. 登录 Cloudflare 控制台，进入 Workers & Pages，创建 Pages 项目。
3. 选择连接 Git 仓库（GitHub / GitLab），授权后选中目标仓库与生产分支（通常是 `main`）。
4. 填写构建设置（见下节），保存并部署。
5. 等首次部署完成，用分配的 `*.pages.dev` 地址打开站点，逐页检查样式、图片与链接。
6. 后续每次推送到生产分支会自动触发新部署；推送到其他分支会生成预览部署（Preview），便于先看效果再合并。

也可以不用 Git 集成，直接用 Wrangler 上传本地构建产物：

```bash
npx wrangler pages deploy ./dist --project-name=<项目名>
```

## 构建设置

- 构建命令（Build command）：按框架填写，例如 `npm run build`；纯静态 HTML 站点可留空。
- 构建输出目录（Build output directory）：与框架约定一致，常见为 `dist`、`build`、`public`、`out`。
- 根目录（Root directory）：源码不在仓库根目录时才填子目录路径。
- Node 版本：用环境变量 `NODE_VERSION` 或仓库里的 `.nvmrc` 固定，避免构建环境升级导致失败。
- 环境变量在项目设置的 Environment variables 里分 Production / Preview 分别填写；密钥类变量不要写进仓库，本地调试用 `.dev.vars` 并加入 `.gitignore`。

## 自定义域名

1. 在 Pages 项目的 Custom domains 里添加域名（如 `www.example.com` 或根域名 `example.com`）。
2. 若域名 DNS 就在同一个 Cloudflare 账号，控制台会自动创建 CNAME 记录；若 DNS 在别处，按提示手动添加 CNAME 指向 `<项目名>.pages.dev`。
3. 等证书签发完成（通常几分钟），再访问自定义域名确认 HTTPS 正常。
4. 根域名与 `www` 建议只保留一个为主站，另一个用重定向规则（Redirect Rules）跳转，避免重复内容。
5. 切换域名前先降低旧 DNS 记录的 TTL，方便回滚。

## 排障

- 构建失败：先看部署日志最后几十行，常见原因是构建命令写错、输出目录对不上、Node 版本不兼容、依赖安装失败。
- 部署成功但页面 404：多半是输出目录填错，或单页应用（SPA）缺少回退规则——在输出目录放 `_redirects` 文件，内容 `/* /index.html 200`。
- 页面样式丢失：检查资源路径是绝对路径还是相对路径，以及构建产物的 base 路径配置。
- 改了代码线上没更新：确认推送的是生产分支、部署状态为成功，再强刷浏览器排除缓存；必要时到控制台手动 Retry deployment 或清缓存。
- 自定义域名打不开：检查 CNAME 是否指向正确的 `pages.dev` 地址、证书状态是否为 Active、DNS 是否已生效（可用 `dig` 查询）。
- 环境变量不生效：变量改完需要重新部署才生效；注意 Production 与 Preview 是两套，改错环境等于没改。
- 预览部署链接打不开：预览地址带随机子域，确认打开的是最新一次部署的链接，而不是旧的。

## 小习惯

- 每次上线前先看 Preview 部署，确认无误再合并到生产分支。
- 构建设置和域名配置变更后，顺手把这份笔记更新一下，免得下次重新摸索。
