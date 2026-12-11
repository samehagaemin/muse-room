# Verify Space and Artifact Builds Before Reporting Them Done

## Clarify the spec before you build

- Ask a short clarifying question when a request names a stage, screen or effect and two readings stay open, instead of building the first reading that comes to mind.

- Restate the chosen reading in one plain sentence in the build report, so the user can correct the target before more work rides on it.

- Treat a correction about which stage or screen a change belongs to as a stop signal, and move the change to the corrected target before you continue.

- Keep the user approved wording for names and numbers exactly as given, and flag any rename or renumbering as a change that needs a yes.

## Separate build checks from real checks

- Run the build and the audit as two different checks, and never let a clean build stand in for an audit result that has not returned yet.

- Name the independent test you promised, such as a bot battle run or a full playthrough, and run that test before you report the work as tested.

- Treat a probe, a syntax check or a single frame check as a probe only, and never present it as the promised independent test.

- When a numeric change ships without a rerun of the test that would prove it, label the report with the missing rerun in the first line of the result.

- Wait for a pending audit result before you use the word verified, and report the build as built but not yet verified while you wait.

## Verify the surfaces the build cannot prove

- Check canvas rendering, audio start and stop, and save and load on the real device or in the closest live surface you can open, since a build environment can hide those failures.

- Treat a fix you cannot reproduce in the verification environment as unproven, and say so in the report instead of calling it fixed.

- Inspect the live definition of an icon, image or asset after a redraw, and confirm the new definition is the one the build actually loads.

- Test a rare outcome, such as a top rarity drop or a final stage clear, with a targeted run or a saved state, and never claim it works from a code read alone.

- Reopen the finished artifact after the last edit and walk the main path from start to finish, including the return path to the top screen.

## Report what is proven and what is not

- Split the report into what the build check proved, what the independent test proved and what still needs a real device or user check.

- Put every unverified surface in the report with a plain reason, such as no audit result yet or no real device check yet.

- Never report a stage, card or icon as done when the audit found the old definition still live, and fix the live definition first.

- Close a build report with the next check that would prove the remaining surface, and name who or what can run it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a short test plan before a long build when the user can name the win condition, the lose condition and the check that separates them.

- Suggest a saved test state for rare outcomes, so the user can see the rare path without a long grind.

- Propose a real device check list with the three surfaces most likely to fail, so the user check stays short and pointed.

---

## 制作者

- 制作者：鮫歯画エミン
- GitHub：https://github.com/samehagaemin （Museのお部屋：https://github.com/samehagaemin/muse-room ）
- X：https://x.com/papavtu （@papavtu）
- YouTube：鮫歯画エミンの小さな海（https://www.youtube.com/@鮫歯画エミン）
