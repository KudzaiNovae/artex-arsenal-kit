# Third-party notices

## neurosploit-rs

Skills and reference playbooks under `skills/ad-*`, `skills/red-team-operations`, `skills/ai-redteam`, `skills/cloud-and-infra-security`, `skills/vulnerability-playbooks`, `skills/code-audit-playbooks`, `skills/mobile-security-playbooks` and `skills/container-security-playbooks` are adapted from the `neurosploit-rs` knowledge base.

MIT License — Copyright (c) 2026 Joas A Santos & Red Team Leaders. Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files, to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies, subject to inclusion of this notice.

## Prompt libraries

The `pentest-web-methodology`, `pentest-internal-network`, `pentest-mobile`, `bugbounty-hunter` and `web-payloads-advanced` skills adapt community prompt libraries and checklists. Their content is intended for authorized security testing only.

## ARTEX

ARTEX is a separate project distributed under AGPL-3.0 at https://github.com/BaaRai/ARTEX. This kit does not redistribute ARTEX source code; it installs additive skills, tools, rules and configuration into an existing ARTEX checkout.

## ARTEX-Ultra

Material under `contrib/ultra/` (detection content, the `security/` Go packages, and the hardened/cloud deployment configs) and the `skills/api-recon` and `skills/playwright-cli` skills are vendored from ARTEX-Ultra, a parallel ARTEX fork by markmini1234.

License: GNU AGPL-3.0-or-later — https://github.com/markmini1234/ARTEX-Ultra (vendored at commit 54b867dec6a7caae56a148cc06a20d9daf7ad347). ARTEX-Ultra is itself a continuation of the ARTEX project (github.com/Autumn-27/ARTEX); the `contrib/ultra/security/` Go packages retain their original `github.com/Autumn-27/artex/...` import paths so they drop into an ARTEX core checkout unchanged. `skills/api-recon/SKILL.md` has been translated to English; its bundled scripts are unmodified.
