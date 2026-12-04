---
layout: post
title: "Antigravity Login Issue | Solution"
subtitle: "Google Antigravity 登录故障排查"
date: 2026-12-04 00:00:00 -0800
header-style: text
catalog: true
permalink: /2026/12/04/antigravity-login-issue-solution/
tags:
  - Google
  - Antigravity
---

浏览器里已经登录 Google，Antigravity 却一直转圈。也有人卡在账号资格检查或反复收到验证提示。这篇文章按报错和界面提示整理排查步骤，方便从眼前遇到的问题查起。

## 1. 浏览器登录成功，Antigravity 一直转圈

如果浏览器已完成登录，客户端仍无响应，或显示 `There was an unexpected issue setting up your account`，可以先检查两边的网络连接。浏览器能访问 Google 时，桌面客户端仍可能走另一条网络通路。

1. 如果已经在使用代理，检查系统代理是否也覆盖桌面客户端。原文建议在代理客户端中开启 TUN 或虚拟网卡模式后重试。
2. 从 Antigravity 客户端重新发起登录。完成浏览器授权后，回到客户端查看登录状态。
3. 如果客户端提示账号不符合资格或需要验证，按下文对应的提示继续排查。

原文还记录了第三方 Antigravity Tools 的账号切换方案。Google 官方 FAQ 说明，在官方运行环境之外直接用第三方工具使用 Antigravity 凭证或服务权益，可能导致 Antigravity 访问被暂停。建议优先通过官方客户端排查。[Google 官方 FAQ][faq] · [飞书原文与配图][source-network]

## 2. 账号不符合资格

如果界面提示账号不符合资格，原文以 `count ineligible` 记录了这一现象。可以依次检查账号关联地区、年龄和账号类型。

1. 用需要登录 Antigravity 的账号打开 [Google 服务条款][google-terms]，查看账号关联的国家或地区。
2. 对照 [Antigravity 官方 FAQ][faq] 中的可用地区名单。如果账号关联地区有误，可按真实情况提交 [地区修改申请][country-form]，等待 Google 处理。
3. 确认账号符合年龄要求。如果使用的是公司或学校管理的 Google 账号，向管理员确认组织是否允许访问，以及当前登录方式是否需要许可。

[飞书原文与配图][source-eligibility]

## 3. Further Action 或 Verify 要求扫码

点击 **Verify** 后，如果浏览器显示二维码，先尝试用手机原生相机扫描。原文还记录了另一种做法，即在手机或平板上登录 Google App，再用应用内的扫码功能完成验证。Google 是否继续要求短信验证，取决于实际页面的提示。

验证完成后，回到客户端点击 **Sign in again**，重新登录目标账号。如果再次出现 **Verify**，接着检查第 4 节。

[飞书原文与配图][source-qr]

## 4. Verify 和 Sign in again 反复循环

如果浏览器已经提示验证成功，客户端却仍回到 **Verify**，可以单独检查目标账号的年龄验证状态。Google 官方 FAQ 说明，Antigravity 面向年满 18 岁的用户。符合年龄要求但年龄尚未验证的用户，可按 Google 页面提示完成验证。

1. 确认浏览器里登录的是要在 Antigravity 中使用的账号。
2. 打开 [Google 年龄验证][age-verification]，按页面提供的方式操作。原文记录了自拍和上传证件两种方式，实际选项以页面为准。
3. 验证完成后回到 Antigravity，再尝试登录。如果循环持续出现，可以记录完整报错，并检查账号资格和客户端网络。

[Google 官方 FAQ][faq] · [飞书原文与配图][source-verify]

## 5. Unexpected issue 和其他错误

如果客户端给出了更具体的报错，可以用下表决定先检查哪里。表中的可能原因来自原文的排障经验。

| 报错或现象 | 可能原因 | 可以先试 |
| --- | --- | --- |
| `EOF` | 连接提前结束，可能与网络连通性有关 | 检查客户端网络后重新登录 |
| `invalid_grant` | OAuth 授权状态可能已失效 | 如果界面提供 **Continue with different account**，选择该入口重新授权原账号 |
| `context deadline exceeded` | 请求超时 | 网络恢复稳定后重试 |
| 其他 `Unexpected issue` | 需要更多报错细节 | 记录完整错误，优先检查客户端连接，再按账号资格和验证状态排查 |

[飞书原文与配图][source-errors]

## 资料来源

- 登录现象、操作经验和配图出自[飞书《反重力登录问题解决办法》][source]。配图可在各节的原文链接中查看，访问权限由飞书文档设置决定。
- 账号地区、年龄、组织账号访问和第三方工具的说明参照 [Google Antigravity 官方 FAQ][faq]。

[faq]: https://antigravity.google/docs/faq
[google-terms]: https://policies.google.com/terms
[country-form]: https://policies.google.com/country-association-form
[age-verification]: https://myaccount.google.com/age-verification
[source]: https://ucnxcjktm2c3.feishu.cn/wiki/GONbwc1E4irr1gk0URIc9yfxnrh
[source-network]: https://ucnxcjktm2c3.feishu.cn/wiki/GONbwc1E4irr1gk0URIc9yfxnrh#Ll3pdCOILoL8dQxunURcRQcgn9b
[source-eligibility]: https://ucnxcjktm2c3.feishu.cn/wiki/GONbwc1E4irr1gk0URIc9yfxnrh#H9xbdG6RYoPvIMxlgl9c99dWnbe
[source-qr]: https://ucnxcjktm2c3.feishu.cn/wiki/GONbwc1E4irr1gk0URIc9yfxnrh#VELpdt4TTodXCpxoVXkcaUbZnaf
[source-verify]: https://ucnxcjktm2c3.feishu.cn/wiki/GONbwc1E4irr1gk0URIc9yfxnrh#MnXCdgjGyoMfnmxsAPGcBWMbnLe
[source-errors]: https://ucnxcjktm2c3.feishu.cn/wiki/GONbwc1E4irr1gk0URIc9yfxnrh#CEnPdeM7qotqvYx7a0fcxNw9nhg
