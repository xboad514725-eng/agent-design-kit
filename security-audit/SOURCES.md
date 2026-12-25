# Sources used in the security audit

Each entry: what it is, where it lives, the exact revision, and what it was used for. Pin these revisions when repeating the audit; pull newer ones deliberately, not by accident.

| Source | Repo | Path | Revision | Used for |
| --- | --- | --- | --- | --- |
| Cloudflare security-audit skill | https://github.com/cloudflare/security-audit-skill | `skills/security-audit/SKILL.md` plus `ATTACK-CLASSES.md`, `WEB-PROTOCOL-AND-AUTH.md`, `DATA-ISOLATION-AND-LIFECYCLE.md`, `CLOUD-AND-DEPLOYMENT.md`, `CLIENT-SIDE.md`, `VALIDATION-AND-REPORTING.md` | commit `ff8913ca900023b4b50b7d0db54fb9c321d7d29f` (2026-12-17) | The method: what counts as a finding, the boundary test, the severity anchors (critical / high / medium / low), and the rule that a candidate without a real boundary violation is not a finding. |
| Anthropic code-review skill | https://github.com/anthropics/knowledge-work-plugins | `engineering/skills/code-review/SKILL.md` | commit `2d6f7e22dd25593f0f748010430ef86f19659735` (2026-03-13) | Review dimensions used as a checklist: injection, authn/authz flaws, secrets in code, path traversal, SSRF, plus the performance and correctness lenses. |
| Bitwarden security review skill | https://github.com/bitwarden/ai-plugins | `plugins/bitwarden-security-engineer/skills/perform-security-review/SKILL.md` | commit `44659bdf648f7293838fb2b9eb43e1dbac5496e4` (2026-09-14) | Review structure: code, secrets, dependency and configuration checks; the reporting shape (severity, file, line, evidence). Its `gh`-based automation was not run. |
| OWASP ASVS 5.0.0 | https://github.com/OWASP/ASVS | `5.0/docs_en/OWASP_Application_Security_Verification_Standard_5.0.0_en.csv` (tag `v5.0.0`) | 345 requirements; file sha256 `98c8fe911b9edb403af8ee05d3ce8201ecac2659e313b053890a62847cdcf680` (copy in this folder) | The requirement numbering used in the pass/fail table, e.g. V6.3.1 brute force, V11.4.2 password hashing, V8.4.1 cross-tenant controls, V13.3.2 least privilege on secrets, V3.4.1 HSTS, V6.3.2 default accounts. |

## Local copies kept for reuse

- `/workspace/security-audit-skill/` — full shallow clone of the Cloudflare skill at the commit above.
- `/workspace/skills/anthropic-code-review.md` — the Anthropic `SKILL.md` as fetched.
- `/workspace/skills/bitwarden-security-review.md` — the Bitwarden `SKILL.md` as fetched.
- `/workspace/skills/asvs-5.0.0.csv` — the ASVS CSV (same bytes as `asvs-5.0.0.csv` here).

## ASVS result for the 2026-12-25 ps-shop pass

| Requirement | Result |
| --- | --- |
| V6.3.1 brute force / rate limiting on login | FAIL before (no limit), PARTIAL after (5 tries then a 3-minute cooldown, per IP) |
| V11.4.2 passwords stored with a password hashing function | FAIL (`sha256(salt + password)`) |
| V8.4.1 cross-tenant controls | PASS after the RLS fix (was FAIL: every table open to `anon`) |
| V13.3.2 least privilege on secret assets | PASS after the fix (one deliberate public read on `branches`) |
| V3.4.1 HSTS | FAIL (not sent) |
| V6.3.2 default accounts | PASS (cashier `admin` and owner `ismail` both have generated passwords) |
