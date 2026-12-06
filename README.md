# Luogu preference better

洛谷（luogu.com.cn）界面优化的单文件用户脚本：统一圆角、主题壁纸与毛玻璃、明暗自适应、全屏搜索、卡片化。

## 安装

1. 浏览器装 [Tampermonkey](https://www.tampermonkey.net/)（或 Violentmonkey）。
2. 点这个链接，Tampermonkey 会弹出安装页：

https://raw.githubusercontent.com/Null-in-null/Luogu-Preference-Better/main/luogu-skin.user.js

> raw 地址有几分钟 CDN 缓存，刚推上去可能还是旧版，等一会儿或强制刷新。

脚本里已写好 `@updateURL` / `@downloadURL`，装完以后新版本会自动更新（Tampermonkey 默认 24 小时查一次，也可以在脚本列表点「检查更新」立刻查）。

## 功能

* 全站统一圆角与卡片化版面
* 跟随洛谷主题壁纸：顶栏、左右竖栏、卡片同一套半透明纸色，可开毛玻璃
* 明暗自动识别；暗色下左竖栏、顶栏、面包屑的字色取主题里配置的字体色
* 分区分层蒙版、犇犇块级圆角
* 全屏搜索：题目 / 用户 / 文章 / 比赛 / 讨论 / 题单 六类，支持模糊匹配
* 搜索快捷键：Ctrl+K 打开，Esc 收起；光标在输入框或编辑器里时不抢键
* 搜索结果边搜边出，首屏不到一秒，整批两三秒内出齐
* 团队帖只搜自己团队的，别人的团队帖不会混进来
* 右上角个性化卡片：跟手定位，点外部或滚动时收起，暗色下点开即黑，模糊不随毛玻璃开关变化
* 暗色悬停高亮：卡片、列表行、按钮在暗色下用压暗的深色，不发白
* 用户与比赛的悬停气泡、@提及的用户卡
* 关注按钮按状态显隐：自己不显示，已拉黑的用户也不显示
* 题号带难度色带，翻页、切换页面后不掉色
* 毛玻璃跟随站点的性能模式：站点自动关闭时与手动关闭表现一致
* 首页收藏题单进度：题单名 + 已完成/总数 + 环形进度，环色取题单内出现最多的难度色，全部做完变绿勾；只读本地记录，不发网络请求
* 受限页面（权限不足、审核中、已删除等）右下角提供「在洛谷保存站查看这一页」的跳转入口
* 首页提供检查脚本更新的入口
* 支持 luogu.com.cn 与 luogu.com 两个域名
* 暗色白块清扫，控制台可用 `\\\_\\\_lgvZero()` 自查还有哪些块没压平

## 排障

浏览器控制台里可以直接用：

* `\\\_\\\_lgvVer`：当前运行的版本号
* `\\\_\\\_lgvZero()`：列出暗色下仍是白底的元素
* `\\\_\\\_lgvDiag()`：打印当前页面识别到的主题、纸色、毛玻璃状态
* `\\\_\\\_lgvWhite()`：列出被判为需要压平的元素

\---

# Luogu preference better (English)

A single-file userscript that polishes the luogu.com.cn interface: unified rounded corners, theme wallpaper and frosted glass, automatic light/dark adaptation, a full-screen search, and a card-based layout.

## Install

1. Install [Tampermonkey](https://www.tampermonkey.net/) in your browser (or Violentmonkey).
2. Click the link below and Tampermonkey will open the install page:

https://raw.githubusercontent.com/Null-in-null/Luogu-Preference-Better/main/luogu-skin.user.js

> The raw URL sits behind a CDN cache for a few minutes. If you just pushed an update it may still serve the old version — wait a moment or force-refresh.

`@updateURL` / `@downloadURL` are already set, so new versions update automatically (Tampermonkey checks once every 24 hours by default; you can also open the script list and hit "Check for updates").

## Features

* Unified rounded corners and a card-based layout across the whole site
* Follows the Luogu theme wallpaper: the top bar, sidebars and cards share one translucent paper color; frosted glass can be turned on
* Automatic light/dark detection; in dark mode the left sidebar, top bar and breadcrumb text take the font color configured in the theme
* Layered masks between sections, block-level rounded corners for Benben
* Full-screen search over six categories — problems, users, articles, contests, discussions and training lists — with fuzzy matching
* Search shortcuts: `Ctrl+K` opens, `Esc` closes; keystrokes are not captured while the cursor is in an input or an editor
* Results stream in while you type — first screen in under a second, the full batch within two or three seconds
* Team posts are scoped to your own teams; other teams' posts never leak in
* Personalization card at the top right: tracks the trigger, closes on outside click or scroll, opens already black in dark mode, and keeps its blur regardless of the frosted-glass toggle
* Dark-mode hover highlight: cards, list rows and buttons use a deepened tone instead of turning white
* Hover popovers for users and contests, plus user cards for @mentions
* Follow buttons show only when relevant: hidden on your own profile and on users you have blocked
* Problem IDs carry difficulty color bands that survive pagination and page switches
* Frosted glass follows the site's performance mode: an automatic shutdown behaves the same as a manual one
* Favorite training-list progress on the home page: list name + solved/total + a ring indicator; the ring color is the most frequent difficulty in that list, and it turns into a green check when everything is solved — read from local data only, no network requests
* Restricted pages (insufficient permission, under review, deleted, etc.) get a "view this page on the Luogu archive site" link at the bottom right
* An update-check entry on the home page
* Supports both luogu.com.cn and luogu.com
* Dark-mode white-block sweep; use `\\\_\\\_lgvZero()` in the console to find blocks that are still not flattened

## Troubleshooting

Available in the browser console:

* `\\\_\\\_lgvVer` — the version currently running
* `\\\_\\\_lgvZero()` — list elements that are still white in dark mode
* `\\\_\\\_lgvDiag()` — print the detected theme, paper color and frosted-glass state
* `\\\_\\\_lgvWhite()` — list elements classified as needing flattening

