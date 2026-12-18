<!-- Spec. Status: ready-for-agent. Published here because Issues are disabled on this fork. -->
<!-- Superseded during implementation: the opening filter falls back to All when nothing needs
     attention, instead of staying on Needs you. The tickets' acceptance criteria and the shipped
     code, changelog and guides follow the fallback. -->

# Herd console: open on what needs you, drop empty card facts

## Problem Statement

I am a person supervising a herd of coding agents from a Herd block in Tern. I open the console for one reason: to find out which agent needs me right now. The console does not answer that question first.

- **It opens on All terminals.** The list shows every working, idle and finished terminal in tree order. A blocked builder can be anywhere in it, so I scan the rows and read the status column to find the two that wait on me. The "Needs you" count is rendered at the same size and weight as the tab label, so it does not draw the eye.
- **The selected-terminal card is mostly empty for ordinary terminals.** A terminal whose program does not report a model shows `Model —`. A lead with no parent shows `Parent none`. A leaf shows `Children none`. These rows take space and give no information, and they push the facts I do need (status age, worktree, exit details) further down. On a narrow pane the card sits under the table, so every empty row costs table rows.

The result is that the first screen shows system inventory rather than the thing I came for, and the detail card reads heavier than it is.

## Solution

- **The console opens on Needs you.** The first screen lists only blocked and errored terminals in the current run scope. When none need me, the view says so in one line instead of silently switching to another filter. Counts on All / Working / Done stay on their tabs, and I can still switch with `1`–`4` or Tab.
- **The card shows only facts that carry information.** A fact whose value is unknown, absent or zero is not drawn. Status, agent, turn, worktree and exit details stay; `Model —`, `Parent none` and `Children none` disappear. A real model, a real parent or a real child count still shows.

Nothing else about the console changes: polling, actions, run scopes, Activity, artifacts and the status segment behave as before.

## User Stories

1. As a person opening the console, I want it to open on Needs you, so that the agents waiting on me are the first thing I see.
2. As a person opening the console with two blocked builders, I want both of them on the first screen without scrolling, so that I can act on them at once.
3. As a person opening the console when nothing needs me, I want the Needs you view to say that no terminal needs me, so that I know the empty list is good news and not a broken load.
4. As a person who deliberately left the console on Working, I want it to reopen on Working after a reload or restart, so that my saved choice is respected.
5. As a person switching to All with `1`, I want the full tree back in tree order, so that I can still see everything.
6. As a person cycling filters with Tab, I want the same four filters in the same order, so that my key habits keep working.
7. As a person, I want the Needs you tab to show its count next to the label, so that I can see whether there is anything to do before reading rows.
8. As a person arriving through next-needs-you navigation, I want the target terminal selected and visible in Needs you, so that navigation and the default view agree.
9. As a person with a saved run scope, I want the default view to respect that scope, so that I only see the agents in the run I am watching.
10. As a person with a stale list because hc stopped answering, I want Needs you to keep showing the last good blocked rows with the stale marker, so that I am not told "nothing needs you" when the data is old.
11. As a person, I want the filter tabs to stay in the head of the table, so that switching filters needs no new control.
12. As a person reading the selected card, I want no row for a model the program did not report, so that the card has no empty rows.
13. As a person reading the selected card, I want no row for a parent the terminal does not have, so that leads do not show `Parent none`.
14. As a person reading the selected card, I want no row for children when there are none, so that leaves do not show `Children none`.
15. As a person reading the card of a lead with eight builders, I want to see `Children 8`, so that the real count is not lost.
16. As a person reading the card of a builder, I want to see its parent, so that I know which lead it reports to.
17. As a person reading the card of a terminal that reports a model, I want to see the model, so that the fact is there when it exists.
18. As a person reading the card of a finished terminal, I want the exit code, signal and reason, so that I can tell success from failure.
19. As a person reading the card on a narrow pane, I want the shorter card to leave more room for the table, so that I see more terminals at once.
20. As a person, I want Status, Agent, Turn, Started, Worktree, Where and Run to keep showing as before, so that the card still answers what a terminal is and where it runs.
21. As a person, I want the card's primary action to stay Watch, so that the main action does not move.
22. As a person, I want the card's action buttons to stay where they were, so that Attach, Logs, Send, Worktree and Interrupt are in their usual places.
23. As a person, I want the keyboard legend in the dock to stay correct, so that `1`–`4` and Tab still describe the filters.
24. As a plugin maintainer, I want the default filter decided in one place, so that a later change does not need a hunt.
25. As a plugin maintainer, I want a fixture screenshot that shows the Needs you default, so that the change is reviewed visually.
26. As a plugin maintainer, I want a fixture screenshot where the card has no empty rows, so that the trimmed card is reviewed visually.
27. As a plugin maintainer, I want the action checks to assert that working rows are absent on first open, so that the default is protected by a test.
28. As a plugin maintainer, I want the action checks to assert that an empty fact label is absent and a present one is not, so that the trimming is protected by a test.
29. As a plugin maintainer, I want the user guide and the changelog to describe the new default and the trimmed card, so that users are not surprised.
30. As a person using the next / previous needs-you global shortcuts, I want them to behave as before, so that nothing about that flow changes.
31. As a person with subtree focus saved, I want the console to reopen with that focus and on Needs you, so that saved presentation state is kept.
32. As a person, I want an unread Activity badge to still show in the head, so that trimming the card does not hide notifications.

## Implementation Decisions

- **Default filter is `needs`.** The host decides the initial filter when it creates a block's state. A saved filter still wins over the default; the default applies only when there is no saved filter or the saved value is not one of the four filters. The default is a named constant beside the filter list, not a literal in two places.
- **Needs you has an explicit empty state.** When the filter is Needs you and the scoped list has no blocked or errored terminal, the view shows one muted line saying no terminal needs you. It stays on Needs you; it does not fall back to All. When the list is stale, the existing stale marker in the head stays visible, and the empty line says the list is stale rather than claiming nothing needs attention.
- **The filter list, order and key bindings do not change.** All, Needs you, Working, Done remain in that order for `1`–`4` and Tab / Shift+Tab.
- **Next / previous needs-you navigation is unchanged.** It already selects the target and switches to Needs you; with the new default it no longer has to switch on first use.
- **Card facts are omitted when they carry no information.** The decision is made where the card's fact rows are assembled, per row: Model is omitted when no model is known; Parent is omitted when the terminal has no parent; Children is omitted when the terminal has no children. A row that is present keeps its current label and value.
- **No other fact row changes.** Status, Says, Agent, Turn, Started, Exit, Worktree, Where and Run keep their current rules, including the muted placeholders for an unknown turn and an unknown worktree, which the guide documents and which tell the reader that a value was expected.
- **Card height estimation follows the rows that are drawn.** The existing estimate that counts fact rows for layout must count only the rows actually added, so the table keeps the height the card gives back.
- **No change to data, polling or actions.** The terminal record, the two-second list poll, send / interrupt / attach, run scopes, Activity ledger and artifact discovery are untouched.
- **The dock legend and tab titles are unchanged.** They already describe four filters; only which one is active on open changes.
- **Docs follow the behavior.** The plugin guide's page description and key table describe the Needs you default and the empty line, and its card description no longer promises Model / Parent / Children rows. The root README's feature list mentions the default. The changelog gets a Changed entry for the default and a Changed entry for the card.

## Testing Decisions

- **A good test asserts what a person can see or do, not how it was computed.** For this change that means the text of the rendered tree: which filter tab is active, which terminal names are listed, and which fact labels appear on the card. Tests must not read internal state fields to check the default, and must not assert on source text.
- **One existing seam: the isolated screenshot harness with its action hook.** It copies the plugin, pins the fake hc, drives a private control socket and reads the element tree. It already supports both "this text is present" and "this text is absent", which is the only way to test a removed row. No new seam is needed.
- **Default filter.** One action case on the existing demo scenario: after the block settles on first open, the tree contains the active Needs you tab and the blocked builder names, and does not contain the working builder names. A second case restores a saved Working filter and asserts the working builder is listed, which protects the saved-choice rule.
- **Empty Needs you.** One case on a scenario with no blocked or errored terminal asserts the empty line is present and the active tab is still Needs you.
- **Card trimming.** One case selects the lead (no parent, no model) and asserts the card contains its Status and Worktree labels and does not contain the Model or Parent labels; a second selection on a builder asserts the Parent label is present. The existing detail case, which already waits for the selected card, is the prior art for waiting on card text.
- **Layout regression.** Wide and narrow screenshots of the demo scenario are taken and opened by hand: the narrow one must show the table gaining height from the shorter card.
- **Static gate.** The pinned Luau type check runs over every plugin module and must pass.
- **Prior art.** The existing needs-filter, needs-cycle, scope-summary and detail cases in the action hook use the same wait-then-assert-on-tree pattern and the same demo / scopes fixtures.

## Out of Scope

- Changing how the Needs you count is styled on its tab, or making it the most prominent element on the page.
- Reordering the filter tabs or changing their key bindings.
- Collapsing the head's five buttons, or any other change to the head row.
- Folding the unreachable-machine card into one line.
- Increasing table row density or sorting blocked terminals to the top of All.
- Moving Send / Interrupt / Attach into a secondary "intervene" group.
- Replacing the two-second list poll with hc's event stream.
- Removing or folding run scopes, Activity or artifacts.
- Any change to hc interaction, confirmation dialogs or the single-window action mailbox.

## Further Notes

- This spec covers the first and fourth items of a five-item interaction review. The other three (unreachable card, head buttons, row density) are separate and deliberately left out so this change stays small and reviewable.
- The Needs you default also closes a small inconsistency: next-needs-you navigation already switched the console to Needs you, so the console's own default disagreed with where navigation sent it.
- The empty Needs you state is intended to read as good news. Its wording should say that nothing needs attention, not that the list is empty, and it must not reuse the loading or error states.
- The plugin guide documents the muted placeholders for an unknown turn and an unknown worktree. Those two are kept on purpose: they mark a value that exists in the data model but is missing, whereas Model, Parent and Children are simply not applicable to many terminals.
- The plugin directory may be linked into a live Tern window; work in a copy and copy back a complete change, as the repository guide requires.
