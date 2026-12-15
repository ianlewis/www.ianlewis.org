---
layout: post
title: "TIL: Faster Let's Encrypt Certificate Expiration"
date: "2026-12-15 00:00:00 +0900"
blog: til
tags:
    - security
render_with_liquid: false
---

This was announced quite a while ago (December 2, 2025), but Let's Encrypt is
[reducing the duration](https://letsencrypt.org/2025/12/02/from-90-to-45.html)
of its certificates from 90 days to 64 days on February 10, 2027, and to 45 days
on February 16, 2028.

Apparently, after you solve a domain challenge you can currently request a
certificate for 30 days, even though typically tools like `certbot`, `lego`, and
`cert-manager` will request it immediately. This duration is also being lowered
to 7 hours in 2028.

This makes sense given faster attacks using AI, potentially faster breaking of
encryption, and since certificate renewal can be an automated process.
