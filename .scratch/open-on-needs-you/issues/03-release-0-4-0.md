# 03: Release 0.4.0 with screenshot verification

**What to build:** the person updating Herd gets one release that carries the compact masthead, telemetry ribbon, segmented filter and denser ledger already waiting under Unreleased, plus the Needs you default and the trimmed card. Before anything is tagged, the two earlier interface changes are checked visually, because no screenshot has been taken of them yet.

**Blocked by:** 01 Default the console to Needs you; 02 Card shows only facts that carry information

**Status:** ready-for-agent

Milestone: M2 · A lighter card

- [ ] Wide and narrow screenshots of the compact masthead, telemetry ribbon, segmented status filter, denser ledger, natural-height inspector and aligned Activity table are taken from sanitized fixtures and inspected: no wrapping defect, no clipped label, no personal data
- [ ] The Activity head badge is absent in a screenshot with nothing unread and present with unread activity
- [ ] Any defect found in the two earlier changes is fixed and re-shot before the release proceeds; a defect that is not fixed is reported instead of shipped
- [ ] The plugin version is set to 0.4.0
- [ ] The Unreleased entries, including the Needs you default and the trimmed card, become the 0.4.0 section with today's date; an empty Unreleased section sits above; compare links are current
- [ ] The README's expected version text matches 0.4.0
- [ ] The full local check set passes: shellcheck when installed, the type check, the screenshot scenarios, the action checks, and the plugin reloads ready with no problems
- [ ] Every shipped screenshot is under 300 KB, metadata-stripped and used by the README; the privacy grep over the tree and history finds only the intentional fictional names
- [ ] Committed as `Release vX.Y.Z` with the repository-local noreply identity
- [ ] The annotated tag and push wait for the person's explicit approval; nothing is pushed by this ticket on its own
