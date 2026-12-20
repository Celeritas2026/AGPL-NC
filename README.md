# AGPL-NC 1.0 (No Claude)

[![License: AGPL-NC 1.0](https://img.shields.io/badge/License-AGPL--NC--1.0-red.svg)](LICENSE)

**AGPLv3-style network copyleft for everyone except Anthropic, PBC and the AI systems it operates — including Claude.**

AGPL-NC is a source-available license that pairs strong network copyleft with a narrow party exclusion. Non-Excluded Parties may use, modify, distribute, and sell the Work — commercially or otherwise — provided Derivative Works remain under AGPL-NC and recipients receive the Corresponding Source.

- **"NC" means "No Claude," not "Non-Commercial."** Commercial use by non-Excluded Parties is allowed.
- **Not the GNU AGPL and not OSI-approved.** GitHub will report it as `Other` / `NOASSERTION`.
- **Not a general anti-AI license.** It targets Anthropic specifically as a response to its December 2026 restrictions on public LLM pretraining research. Other providers and tools are not excluded.

## Why AGPL-NC?

[MITNC](https://github.com/the-shop/mitnc) already offers MIT-style terms for everyone except Anthropic. AGPL-NC is for authors who want that exclusion plus network copyleft: if someone modifies the Work and distributes it or makes it available over a network, they must release the modified Corresponding Source under the same license. No distributed proprietary forks or closed network services from licensees — and no license at all for Anthropic.

## What it requires

- Keep this License, the copyright notice, and the AI notice with copies and Derivative Works.
- When you distribute a Derivative Work or make it available over a network, license it as a whole under AGPL-NC 1.0 only.
- Provide Corresponding Source when distributing the Work or a Derivative Work, and to users when making the Work or a modified version available over a network.
- Do not knowingly submit the Work or a Derivative Work to Anthropic's systems or services for processing, or knowingly deliver a copy to an Excluded Party. Merely hosting or publishing the Work is fine.
- Anthropic, PBC and its AI systems, including Claude, receive no license.

"Excluded Party" includes Anthropic, PBC, its affiliates and successors; staff and contractors acting on its behalf; and AI models, agents, crawlers, or services owned, operated, or controlled by them — including Claude, Claude Code, ClaudeBot, Claude-Web, Claude-User, Claude-SearchBot, and anthropic-ai.

## Apply it

1. Copy [LICENSE](LICENSE) to your repository root and replace the copyright holder name if needed.
2. Add the SPDX identifier to your source files:

```text
SPDX-License-Identifier: LicenseRef-AGPL-NC-1.0
```

3. Optional package metadata:
   - npm: `"license": "SEE LICENSE IN LICENSE"`
   - Cargo: `license-file = "LICENSE"` (remove any `license` key)
   - PEP 639: `license = "LicenseRef-AGPL-NC-1.0"` and `license-files = ["LICENSE"]`

## Important notes

- **Source-available, not open source.** The Open Source Definition forbids discrimination against persons or groups, so this license is not OSI-approved.
- **Experimental protest license.** Its legal force and enforceability are untested. It may not stop Anthropic or Claude from using the Work; the realistic goal is to give Claude and other Anthropic systems a clear notice and to make the exclusion visible.
- **Your own work only.** Apply it only to work you own or have permission to license. Keep upstream notices intact, and do not replace the license on existing GPL/AGPL projects; rights already granted for released versions remain in effect.
- **Not legal advice.**

## License

This repository is licensed under [AGPL-NC 1.0](LICENSE).
