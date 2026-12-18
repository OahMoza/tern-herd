# 02: Card shows only facts that carry information

**What to build:** the selected-terminal card no longer spends rows on facts that say nothing. A terminal whose program reports no model has no Model row, a lead with no parent has no Parent row, and a leaf has no Children row. A real model, a real parent and a real child count still show. On a narrow pane the shorter card leaves more room for the terminal table.

**Blocked by:** None (can start immediately; runs in parallel with 01)

**Status:** ready-for-agent

Milestone: M2 · A lighter card

- [ ] Selecting the demo lead (`t1n`: no parent, no model) shows a card with no `Model` and no `Parent` label; its Status and Worktree rows are still present
- [ ] Selecting a builder (for example `b1-cart`) shows its Parent row
- [ ] A lead with children shows the real count (the demo lead shows its eight builders), and a terminal with no children shows no Children row
- [ ] A terminal that reports a model still shows its Model row
- [ ] Status, Says, Agent, Turn, Started, Exit, Worktree, Where and Run rows keep their current rules; the muted placeholders for an unknown turn and an unknown worktree are kept on purpose
- [ ] The card's height estimate counts only the rows actually drawn, so the table gains the height the card gives back
- [ ] Watch stays the primary action and the other action buttons stay in their groups
- [ ] An action case asserts the absence of a dropped label and the presence of a kept one on the same card
- [ ] Wide and narrow screenshots show the trimmed card; the narrow one shows the table taller than before; both opened and inspected
- [ ] The plugin guide's card description no longer promises Model, Parent and Children rows for every terminal
- [ ] A Changed entry for the card is added under Unreleased in the changelog
- [ ] The pinned Luau type check passes over every plugin module
