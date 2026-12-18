# 01: Default the console to Needs you

**What to build:** a person opens the Herd console and the first screen already lists only the blocked and errored terminals in the current run scope, instead of every terminal in tree order. When nothing needs attention, the view stays on Needs you and says so in one line. A filter the person deliberately chose before is still restored on reopen.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

Milestone: M1 · Opens on what needs you

- [ ] On first open with no saved filter, the active filter tab is Needs you; the demo fixture's blocked builders (`b5-settings`, `b8-mobile`) are listed and its working builders (`b1-cart`, `b2-checkout`) are not
- [ ] With Needs you active and no blocked or errored terminal in scope, the view shows a single muted line saying no terminal needs you, and the active tab stays Needs you
- [ ] The empty Needs you line does not reuse the loading skeleton or the error card
- [ ] When the list is stale because hc stopped answering, the Needs you view keeps the last good blocked rows and the head still shows the stale marker; it never claims nothing needs attention on stale data
- [ ] A filter saved by the person (for example Working) is restored on reload or restart; the default applies only when there is no saved filter or the saved value is not one of the four filters
- [ ] The four filters keep their order and keys: `1`–`4` and Tab / Shift+Tab behave as before
- [ ] Next / previous needs-you navigation still selects its target and leaves the console on Needs you
- [ ] The default is declared once, as a named constant beside the filter list; no second literal
- [ ] An action case asserts the default on first open (blocked present, working absent) and a second case asserts a saved filter wins
- [ ] Wide and narrow screenshots of the demo scenario show Needs you active; both opened and inspected
- [ ] The plugin guide describes the Needs you default and the empty line; the root README feature list mentions the default
- [ ] A Changed entry for the default is added under Unreleased in the changelog
- [ ] The pinned Luau type check passes over every plugin module
