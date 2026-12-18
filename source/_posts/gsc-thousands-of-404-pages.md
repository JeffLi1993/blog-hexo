---
title: GSC 上万个 404 错误页面怎么查？
date: 2026-12-19 00:00:00
header-img: https://bysocket.com/images/hello-world/header-img.webp
tags:
  - SEO
  - GSC
  - 技术SEO
categories:
  - SEO
---

大型网站，最怕技术重构 或 技术升级一次网站。因为其不太会关心 SEO 纬度。过几天打开 Google Search Console，可能就发现几千、上万个 URL 都 404 了。

![image.png](https://bysocket.com/images/gsc-thousands-of-404-pages/01-gsc-404-overview.png)

现在大家遇到这种问题，第一反应估计都差不多。三下五除二，开始截图，复制几个 URL，或者干脆把表格导出来，一股脑丢给旁边的 AI。

再偷懒一点，直接让 Codex 打开浏览器 GSC 后台，自己去查，哈哈。

这里技术 SEO 里很多问题，确实是 1 就是 1，2 就是 2。一个 URL 返回 200 还是 404，请求一下就知道了。AI 基本能解决完工，而且解决的也很细致，比自己用 Screaming Frog 快多了。

**但有一次我排查下来，发现 AI 给的几个原因都不对。**

**这个 URL 压根儿就不存在，返回 404 很正常。问题是，Google 怎么知道有这么个 URL 的？**

![图 01：地址是谁给的](https://bysocket.com/images/gsc-thousands-of-404-pages/02-who-gave-the-url.png)

## 1. 去 GSC 看一眼「引荐来源网页」

从「未找到 \(404\)」里挑几个 URL，放到 GSC 的「网址检查」里，展开「网页索引编制」，看「发现」下面的 Referring page，也就是「引荐来源网页」。这里不单单一个，可能多个「引荐来源网页」，也会告诉你 sitemap 对应哪个！

![image.png](https://bysocket.com/images/gsc-thousands-of-404-pages/03-gsc-referring-page.png)

讲个我碰到的案例。

当时有几万个 URL，在网站改版后，没多久一下次。某一天增多了。查下来，80% 的 URLs 在 GSC 里显示的引荐来源，都指向其他语言版本的 `/pages`、`/blogs`、`/collections` 这几类列表页、集合页。

你看，单独打开一个 404 页面，能看出啥？**但把引荐来源放到一起看，排查范围一下就小了。**

![图 02：把引荐来源放到一起看](https://bysocket.com/images/gsc-thousands-of-404-pages/04-referring-pages-together.png)

比如，拿一个报 404 的 URL，打开引荐来源里的那个多语言列表页，在渲染后的 HTML 里搜一下这条路径。要是搜到了，再对照其他语言版本，看看同一个位置的链接是怎么拼出来的。

我就是顺着这几类列表页往回查，才把那个藏得挺深的技术问题找了出来。

所以整体上，**先看 URL 总量，再看同类情况的占比，优先处理占比和数量都大的那类 URL。**不过，这个方法也有个前提：GSC 不一定会把引荐来源完整显示出来。

## 2. GSC 没显示来源，怎么办？

我的经验是，有些 URL 明明有引荐来源，GSC 里也不一定会展示。

如果抽查下来，只有零星几个 URL 没显示来源，我就先跳过，换几个同类的 URL ，比如都是商品详情页，比如都是博客详情页继续看 ～

## 3. 批量排查 404，我还会查这 6 项

- **服务器日志。** 捞一下 Googlebot 请求这批 URL 的记录。如果日志里有 Referer，看看指向哪里。

- **Sitemap。** 挑几个报 404 的 URL，在站点地图里搜一下，看看有没有把错误地址批量写进去。

- **站内链接。** 可以让 Codex 查，也可以用 Screaming Frog 这类老工具跑一遍，找到 404 的 URL，看 Inlinks，具体是哪些页面链过去的。

- **Canonical 和 hreflang。** 页面上找不到可以点击的链接，也顺手翻一下 HTML，看看这两个标签里有没有写错地址。多语言站尤其要看各个语言版本指向了哪儿。

- **服务器重定向规则。** 拿几个老 URL 跑一遍，看看是不是跳转之后，反倒跳到了一个不存在的地址。

- **外链。** 看看有没有其他网站还链着改版前的老地址，或者干脆把链接写错了。

![图 03：两种情况，两种修法](https://bysocket.com/images/gsc-thousands-of-404-pages/05-two-fixes.png)

查到这里，有两种情况处理起来就很不一样了。

比如一篇博客换了 URL，老地址还有外链，那就把老地址 301 到这篇博客的新地址。

如果这个 URL 从来就没存在过，是列表页把链接拼错了，那就去改列表页生成链接的逻辑。改完再打开列表页，看看那条错误链接还在不在。等下次 G 更新这个报告，再确认问题有没有解决。

## 4. 小结

![图 04：水龙头没关，拖地没用](https://bysocket.com/images/gsc-thousands-of-404-pages/06-faucet-running.png)

因此遇到大批量 404，我不会急着去 GSC 点「验证修复」。**一个本来就不存在的 URL，你再验证一次，它还是 404。**

按上面的 check list 去排查吧 ～
