# 圣诞互动乐园：GitHub Pages + Supabase 部署说明

## 本版本新增内容

- 保留原有圣诞树动画、灯光模式、飘雪、烟花、星星、音乐、匿名祝福墙。
- DIY 圣诞树：访客选择颜色并点击树枝位置添加装饰球；装饰数据写入 Supabase，在线访客通过 Realtime 同步。
- 许愿星空：访客匿名提交愿望，保存到 Supabase 并展示最新愿望。
- 每日神秘礼物：每个浏览器按本地日期每天可开启一次，使用浏览器 localStorage 记录，不依赖数据库。
- 专属圣诞贺卡：输入收件人和祝福，浏览器本地生成 PNG 图片。

## 1. 更新 Supabase 数据库

1. 登录 Supabase 项目，进入 **SQL Editor**。
2. 打开本目录的 `supabase_setup.sql`，复制全部 SQL 并执行。
3. SQL 会保留原有 `christmas_wishes` 祝福数据，并新增 `christmas_ornaments`、`christmas_stars` 两张表。
4. 匿名访客仅被允许读取和新增数据，不允许通过网页更新或删除记录。

已有项目 URL：

```text
https://vxlijfxqwbnrlwzsvgak.supabase.co
```

## 2. 配置 index.html

找到：

```js
window.CHRISTMAS_SUPABASE_URL = "YOUR_SUPABASE_URL";
window.CHRISTMAS_SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";
```

将 URL 替换为上面的项目 URL；将 `YOUR_SUPABASE_ANON_KEY` 替换为 Supabase 项目 **Settings -> API Keys** 中的 anon / publishable public key。

**不要把 service_role / secret key 放进前端网页。** anon / publishable public key 会被访客看到，这是预期设计，数据访问由 RLS 策略控制。

## 3. 发布到 GitHub Pages

将更新后的 `index.html` 提交到原 GitHub 仓库的 Pages 发布目录（通常是仓库根目录），等待 GitHub Pages 部署完成。`supabase_setup.sql` 不需要上传到网站目录，它只需在 Supabase SQL Editor 执行一次。

网页通过 jsDelivr 加载 Supabase JavaScript SDK，访客浏览器需要能够访问 jsDelivr 和 Supabase 项目。

## 4. 建议验证顺序

1. 打开网站，提交一条匿名祝福，在祝福墙确认可见。
2. 点击“装饰圣诞树”，选择颜色并点击树冠；刷新页面后装饰应仍然存在。
3. 用另一台设备打开网站，确认能看到相同装饰；在线时新装饰应自动同步。
4. 打开“许愿星空”，提交愿望，确认愿望出现在列表中。
5. 点击“每日礼物”，确认出现随机祝福；同一浏览器当天再次点击应提示明天再来。
6. 打开“制作贺卡”，输入内容并生成 PNG 图片。

## 5. 安全和使用边界

- 留言、愿望、装饰均为匿名公开内容，任何访客都可以读取和新增。
- 前端对展示的留言内容进行 HTML 转义；数据库限制文本长度，并对装饰坐标和颜色做约束。
- 匿名公开写入仍可能被刷屏；如网站公开传播，建议后续增加 Cloudflare Turnstile、Supabase Edge Function 限流和管理员审核。
- 当前网页没有提供公开删除入口。管理员可在 Supabase Dashboard 的 Table Editor 中审核和删除不合适的数据。
- 每日礼物使用浏览器 localStorage 限制每天一次；清理浏览器数据或更换设备后可能再次开启。它不是账号级的防重复机制。
- 贺卡在访客浏览器本地生成，不会上传用户输入的收件人或祝福内容。

## 文件

- `index.html`：圣诞互动乐园页面。
- `supabase_setup.sql`：祝福墙、DIY 装饰、许愿星空所需的数据表、RLS 和 Realtime 配置。
