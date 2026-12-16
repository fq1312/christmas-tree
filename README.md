# 圣诞祝福树：GitHub Pages + Supabase 部署说明

## 1. 创建 Supabase 项目
1. 登录 https://supabase.com/ 并创建项目。
2. 进入项目的 **SQL Editor**。
3. 打开并执行 `supabase_setup.sql` 中的全部 SQL。
4. 进入 **Project Settings -> API**（或项目的 API Keys 页面）。
5. 复制 **Project URL** 和 **anon / publishable public key**。

> 绝对不要把 `service_role` / secret key 放进网页。网页中的 anon public key 会被访客看到，这是预期设计，数据安全由 RLS 策略控制。

## 2. 配置 index.html
打开 `index.html`，找到：

```js
window.CHRISTMAS_SUPABASE_URL = "YOUR_SUPABASE_URL";
window.CHRISTMAS_SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";
```

替换为你的 Supabase Project URL 和 anon public key，例如：

```js
window.CHRISTMAS_SUPABASE_URL = "https://abcdefghijk.supabase.co";
window.CHRISTMAS_SUPABASE_ANON_KEY = "你的 anon public key";
```

请使用自己的真实值，不要照抄示例。

## 3. 发布到 GitHub Pages
将配置好的 `index.html` 提交到原 GitHub 仓库，放在 Pages 当前发布目录（通常是仓库根目录），然后等待 GitHub Pages 部署完成。

`index.html` 通过 CDN 加载 Supabase JavaScript SDK，因此访客浏览器需要能够访问 jsDelivr 和你的 Supabase 项目。

## 4. 验证
1. 打开网站，点击“写祝福”，匿名提交一条内容。
2. 点击“祝福墙”，确认能看到刚才的内容。
3. 用另一个浏览器或手机打开网站，再提交另一条祝福。
4. 回到第一个浏览器，在线时应通过 Supabase Realtime 自动看到新祝福；打开祝福墙也可以点击“刷新祝福”。

## 5. 当前匿名模式的安全边界
- 网页不收集昵称或账号，祝福以匿名方式展示。
- RLS 允许公开读取和新增，不允许匿名访客更新或删除记录。
- 数据库限制祝福内容为 1–100 个字符，前端也会转义 HTML，避免留言被当作网页代码执行。
- 这是适合个人活动页的基础方案。公开匿名写入无法仅靠前端彻底防止刷屏；若网站访问量较大或遭遇恶意提交，建议后续增加 Cloudflare Turnstile + Supabase Edge Function 限流/验证码，并增加管理员审核与删除入口。
- 删除不合适的留言请在 Supabase Dashboard 的 Table Editor 中由项目管理员处理。

## 文件
- `index.html`：原圣诞树页面升级版，保留原交互并增加云端祝福墙。
- `supabase_setup.sql`：Supabase 建表、RLS、权限和 Realtime 配置。
