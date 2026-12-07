---
layout: post
title: "TIL: December 7, 2026 - Weekly Reading: Post-Quantum Cryptography"
date: "2026-12-07 00:00:00 +0900"
blog: til
tags:
    - weekly-reading
    - ai
    - security
render_with_liquid: false
---

- [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) -- _Office of the National Cyber Director, National Security Agency, Cybersecurity and Infrastructure Security Agency_

    The U.S. government has released a somewhat vaguely worded statement on
    recent research that has found weaknesses in some widely used cryptographic
    algorithms.

    Apparently,
    [Anthropic](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography),
    Apple, Cloudflare,
    [Google](https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/),
    Meta, Microsoft,
    [OpenAI](https://openai.com/index/joint-statement-post-quantum-cryptography/),
    and Oracle have had access to at least some of the findings and are party to
    the joint statement.

    Unfortunately, there aren't a lot of details and so folks are left to read
    between the lines.

    My [notes](https://readwise.io/reader/shared/01m94s8mdnze97pder44pr0pdv) on
    Readwise.

- [What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory/) -- _Filippo Valsorda_

    Filippo Valsorda is a well regarded cryptographer and security engineer. He
    breaks down the associated [NSA
    advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
    (PDF) and provides some context on what it means for cryptographic
    algorithms. It seems that 256-bit elliptic curve cryptography (ECC) is a lot
    weaker than previously thought. The advisory advises moving to P-384 but the
    main difference between P-256 and P-384 is just the key size, so it's hard
    to have much confidence in that. It's probably a temporary solution.

    RSA also isn't really mentioned so it's unclear if that is also weaker than
    expected. Though, some folks like the Cloudflare CEO have said one should
    [assume it is also affected](https://bsky.app/profile/leahmcelrath.bsky.social/post/3n3qhkje2rk2d).
