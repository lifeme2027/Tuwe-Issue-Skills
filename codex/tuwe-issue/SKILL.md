---
name: tuwe-issue
description: Issue a TuweIssue free master on this PC through https://base.tuwe.com after the mailbox is verified. Use when the user asks to 发行, 免费版发行, 免费留证, or runs /tuwe-issue. Do not use for TuweZip packing, a .kas payment archive, tuwe_issue, or tuwe_pay_extract.
compatibility: Requires Windows PowerShell 5.1 and network access to https://base.tuwe.com. One text body or one file per issue, at most 20MB.
---

# TuweIssue 发行

交互示例在 `references/TuweIssue免费版发行示例.docx`。示例邮箱写为 `xxxx@yyyy.com`。

在本机为用户发行一份免费母版。站点是 `https://base.tuwe.com`。邮箱验证完成后，用响应里的会话调用 `/api/agent/v1`。

默认套餐是 `free`。一次请求只带一份正文或一个文件。不填写价格。不代付，不打开 PayPal，不提交 Kas 交易号，不使用平台钱包。打包支付文件或提取 `.kas` 时改用 `tuwezip`。

会话令牌、验证码、口令和私钥不要写入回复、仓库或命令回显。

## 会话

令牌在 `POST /api/creator/bind` 的 `Set-Cookie` 里，名称是 `tuweissue-creator`，值是 64 位十六进制。后续请求加头 `X-Tuwe-Session`。同一次对话里已有未过期令牌时继续用它。令牌失效时重新绑定。

缺少邮箱时先问用户。发送验证码后停下来，等用户从邮箱读出 4 到 8 位数字。不要自造验证码。返回「验证码已发送，请在十分钟后再试。」时不要重发。

用 PowerShell 5.1 发 UTF-8 字节。不要给 `$HOME` 赋值。

```powershell
$base = "https://base.tuwe.com"
$body = [System.Text.Encoding]::UTF8.GetBytes('{"email":"xxxx@yyyy.com"}')
Invoke-WebRequest -Uri "$base/api/creator/email/send" -Method POST -ContentType "application/json; charset=utf-8" -Body $body -UseBasicParsing
```

绑定：

```powershell
$bind = [System.Text.Encoding]::UTF8.GetBytes('{"email":"xxxx@yyyy.com","emailCode":"135790"}')
$resp = Invoke-WebRequest -Uri "$base/api/creator/bind" -Method POST -ContentType "application/json; charset=utf-8" -Body $bind -UseBasicParsing
$set = [string]$resp.Headers["Set-Cookie"]
$token = [regex]::Match($set, "tuweissue-creator=([0-9a-fA-F]{64})").Groups[1].Value
```

## 发行

`POST /api/agent/v1/issue`。正文和文件只填一项。多个文件就分多次发行，每次一个发行号。

```powershell
$issue = [System.Text.Encoding]::UTF8.GetBytes('{"plan":"free","title":"免费稿","contentText":"正文"}')
$made = Invoke-WebRequest -Uri "$base/api/agent/v1/issue" -Method POST -ContentType "application/json; charset=utf-8" -Headers @{ "X-Tuwe-Session" = $token } -Body $issue -UseBasicParsing
```

上传文件时把文件字节做成 Base64，字段用 `fileName` 和 `contentBase64`。单份作品不超过 20MB。

返回 201。向用户报告 `id`、`workId`、`title`、`plan` 和 `downloadsOpen`。`id` 就是发行号。

用户要查看时：

```powershell
Invoke-RestMethod -Uri "$base/api/agent/v1/orders/$id" -Headers @{ "X-Tuwe-Session" = $token }
```

作品列表是 `GET /api/agent/v1/works`。

## 存入

只有用户明确要求存入 file.tuwe.com 时才发布。

```powershell
Invoke-RestMethod -Uri "$base/api/agent/v1/files/$id/publish" -Method POST -Headers @{ "X-Tuwe-Session" = $token }
```

把返回的 `httpUrl` 和 `fileName` 告诉用户。

## 停下来的情况

用户要标准版时，可以用同一会话把 `plan` 设为 `standard`。未支付时不要调用 publish，也不要代付。

用户要专业版或本地版时停下来。这两档需要用户自己的钱包签名，本 skill 不签名、不付款。

`401` 表示会话无效，重新绑定。`403` 且文案要求钱包签名时停下来。
