---
layout: post
title: "TIL: December 21, 2026 - Weekly Reading: Maintaining Rigor in the AI Era"
date: "2026-12-20 00:00:00 +0900"
blog: til
tags:
    - weekly-reading
    - go
    - ai
render_with_liquid: false
---

- [Go Contributions in the LLM Era](https://go.dev/blog/llm-era) -- _The Go team_

    The Go team put out a blog post setting expectations about contributions to
    Go going forward. This is put out in context of the large number of
    AI-assisted contributions that have been made to Go recently. The post
    states:

    > … going forward, the Go project will expect that contributors have
    > self-reviewed and fully understand their contributions before asking
    > project maintainers to review their code or bug reports.

    To be clear, this is really what contributor should have always been doing.
    Sending in a CL/PR without self-review and self-understanding really puts
    the burden on the reviewer to verify the code's correctness.

    My [notes](https://readwise.io/reader/shared/01m9x596s35bf8t6qc5d5q2h1d) on
    Readwise.

- [Technical Review at Oxide](https://rfd.shared.oxide.computer/rfd/0801) -- _Bryan Cantrill, Oxide_

    Brian Cantrill wrote a very well-written Request for Discussion (RFD) on
    how Oxide should approach technical reviewing in the era of AI. Oxide has
    also taken the approach that code should be reviewed by humans, and that
    authors should self-review their code before submitting it for review.

    I think that it's fairly easy to argue for the rigor (and cost) that comes
    with human review is worthwhile the further down you go in the stack.
    Infrastructure like Oxide's server racks, and compilers like Go are software
    that other software depends on. The software built on top runs the gamut
    between very low impact (e.g., a one off tool) to very high impact (e.g., a
    pacemaker) with varying degrees of rigor required all the way down the
    stack. The lower level you go, the higher amount of rigor that needs be
    planned for.

    My [notes](https://rfd.shared.oxide.computer/rfd/0801) on
    Readwise.

- [Preserving human understanding in the age of superintelligence](https://openai.com/index/preserving-human-understanding/) -- _Kai Chen, OpenAI_

    OpenAI says they are committed to preserving human understanding of their
    models and pacing development to ensure it's maintained. However, there
    aren't a lot of details about what exactly they intend to do and how outside
    researchers will be able to verify their claims.

    The article also kind of speaks as if they have a full understanding of
    current models and it's just the future ones we need to worry about. This
    doesn't match with my experience. Dario Amodei even recently said that we
    don't how current models work on his recent [interview on 60
    minutes](content/til/_posts/2026-12-20-december-21-2026-weekly-reading.md).

    Until model developers start matching words with actions I'm afraid they'll
    lose more of the public's trust.

    My [notes](https://readwise.io/reader/shared/01m9wykr0jn3ftsv6dcbw9h41t) on
    Readwise.
