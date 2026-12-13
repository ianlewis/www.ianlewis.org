---
layout: post
title: "TIL: December 14, 2026 - Weekly Reading: gVisor Vulnerability"
date: "2026-12-14 00:00:00 +0900"
blog: til
tags:
    - weekly-reading
    - security
render_with_liquid: false
---

- [Researchers Chain Four gVisor Flaws to Escape Container Sandbox and Gain Host Root](https://thehackernews.com/2026/12/researchers-chain-four-gvisor-flaws-to.html) -- _Swati Khandelwal, The Hacker News_

    This is an overview post of the gVisor vulnerability that was found by
    researchers at [Xint](https://xint.io/). Folks should upgrade to
    `release-20261130.0` or later.

    The vulnerability chains four different flaws that target the default
    gVisor `systrap` platform and the default
    [`DirectFS`](https://gvisor.dev/blog/2023/06/27/directfs/) feature that lets
    the gVisor sandbox bypass the Gofer and access the container filesystem
    directly.

    The gVisor project doesn't seem to publish advisories for this vulnerability
    or any it's had in the past. Now that they have [become a CNCF Sandbox
    project](https://gvisor.dev/blog/2026/10/02/gvisor-cncf/), I hope they'll
    start being more transparent with security issues and their fixes.

    My [notes](https://readwise.io/reader/shared/01m9hahryw833k6q85cgyne6wt) on
    Readwise.

- [4 Vulnerabilities That Enabled a gVisor Escape: Defense in Depth in the AI Era](https://xint.io/blog/4-vulnerabilities-that-enabled-a-gvisor-escape) -- _Xint_

    This is the technical writeup of the gVisor vulnerability by Xint. This post
    puts more emphasis on the impact of the vulnerability to AI agent sandboxes
    before going into the details of the vulnerability itself. Normally, I would
    read this as the researcher trying to exaggerate the impact of the
    vulnerability to make it seem more important, but gVisor is used quite a bit
    by AI companies themselves. Both OpenAI and Anthropic use gVisor to execute
    code. It also is the sandbox used by
    [Agent Sandbox on GKE](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/machine-learning/agent-sandbox),
    [Agent Substrate on GKE](https://docs.cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate),
    and the OSS [Agent Substrate](https://ate.dev/).

    The actual process chain that is used to gain root access is quite tricky.
    It involves a bug that allows executing syscalls using the a `systrap` stub
    process's seccomp filter.

    With other bugs, the attacker to replace the stub process with their own and
    cause file descriptor reuse to gain access to a host block FD. I'm sure an
    AI was used to find the vulnerability chain, but if it was a human who found
    it, I'd say this was quite clever.

    My [notes](https://readwise.io/reader/shared/01m9pvvzzdv07jvwspjbk4dm90) on
    Readwise.
