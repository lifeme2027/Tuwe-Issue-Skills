---
name: tuwe-issue
description: Issue a TuweIssue free master on this PC through https://base.tuwe.com after the mailbox is verified. Use when the user asks to issue a free master, leave a free record, or runs /tuwe-issue. Do not use for TuweZip packing, a .kas payment archive, tuwe_issue, or tuwe_pay_extract.
compatibility: Requires Windows PowerShell 5.1 and network access to https://base.tuwe.com. One text body or one file per issue, at most 20MB.
---

# TuweIssue issue

Issue one TuweIssue free master on this Windows PC through https://base.tuwe.com. Follow these steps when the user asks to issue a free master, leave a free record, or run tuwe-issue.

The worked example for a person to read is `references/tuwe-issue-free-example.docx`. The sample mailbox is xxxx@yyyy.com. Follow this instruction when you act.

Issue one free master on this PC. The site is `https://base.tuwe.com`. After the mailbox is verified, call `/api/agent/v1` with the session from the response.

The default plan is `free`. One request carries one text body or one file. Do not set a price. Do not pay on the user's behalf, open PayPal, submit a Kas transaction id, or use the platform wallet. For packing a payment file or extracting a `.kas` archive, use `tuwezip`.

Do not write the session token, verification code, password, or private key into a reply, a repository, or command output.

## Session

The token is in the `Set-Cookie` header of `POST /api/creator/bind`. The cookie name is `tuweissue-creator`. The value is 64 hexadecimal characters. Send it on later requests as `X-Tuwe-Session`. Reuse an unexpired token from the same conversation. Bind again when the token is no longer valid.

Ask for the mailbox when it is missing. After sending the code, stop and wait until the user reads 4 to 8 digits from the mailbox. Do not invent a code. When the response says the code was already sent and to wait ten minutes before trying again, do not send it again.

Send UTF-8 bytes with PowerShell 5.1. Do not assign `$HOME`.

```powershell
$base = "https://base.tuwe.com"
$body = [System.Text.Encoding]::UTF8.GetBytes('{"email":"xxxx@yyyy.com"}')
Invoke-WebRequest -Uri "$base/api/creator/email/send" -Method POST -ContentType "application/json; charset=utf-8" -Body $body -UseBasicParsing
```

Bind:

```powershell
$bind = [System.Text.Encoding]::UTF8.GetBytes('{"email":"xxxx@yyyy.com","emailCode":"135790"}')
$resp = Invoke-WebRequest -Uri "$base/api/creator/bind" -Method POST -ContentType "application/json; charset=utf-8" -Body $bind -UseBasicParsing
$set = [string]$resp.Headers["Set-Cookie"]
$token = [regex]::Match($set, "tuweissue-creator=([0-9a-fA-F]{64})").Groups[1].Value
```

## Issue

`POST /api/agent/v1/issue`. Fill either the text body or the file, not both. Issue several files as separate requests, each with its own issue id.

```powershell
$issue = [System.Text.Encoding]::UTF8.GetBytes('{"plan":"free","title":"Free draft","contentText":"Body text"}')
$made = Invoke-WebRequest -Uri "$base/api/agent/v1/issue" -Method POST -ContentType "application/json; charset=utf-8" -Headers @{ "X-Tuwe-Session" = $token } -Body $issue -UseBasicParsing
```

When uploading a file, Base64-encode the file bytes and use the fields `fileName` and `contentBase64`. One work is at most 20MB.

A success response is 201. Report `id`, `workId`, `title`, `plan`, and `downloadsOpen` to the user. `id` is the issue id.

When the user wants to look it up:

```powershell
Invoke-RestMethod -Uri "$base/api/agent/v1/orders/$id" -Headers @{ "X-Tuwe-Session" = $token }
```

The work list is `GET /api/agent/v1/works`.

## Store

Publish to file.tuwe.com only when the user explicitly asks to store it there.

```powershell
Invoke-RestMethod -Uri "$base/api/agent/v1/files/$id/publish" -Method POST -Headers @{ "X-Tuwe-Session" = $token }
```

Tell the user the returned `httpUrl` and `fileName`.

## When to stop

When the user asks for the standard plan, set `plan` to `standard` in the same session. Do not call publish while it is unpaid, and do not pay on the user's behalf.

Stop when the user asks for the pro plan or the local plan. Those plans need the user's own wallet signature. This skill does not sign and does not pay.

`401` means the session is invalid. Bind again. Stop on `403` when the message requires a wallet signature.
