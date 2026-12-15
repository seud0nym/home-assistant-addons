# home-assistant-addons

Instructions for Claude Code in this repository.

## CodeRabbit review comments

CodeRabbit reviews every PR and fixes its own findings with its Fix comments feature. Hand them back to it; do not
fix them yourself.

- Never edit code to address a review comment from `coderabbitai`, and never resolve a CodeRabbit thread you want
  fixed: Fix comments skips resolved threads.
- To decline a CodeRabbit comment (out of scope, or wrong), reply with the reason and resolve its thread *before*
  triggering Fix comments, so CodeRabbit does not apply it.
- Trigger the fixes with one PR comment (REST, which works in local and cloud sessions):
  `gh api repos/{owner}/{repo}/issues/<pr>/comments -f body="@coderabbitai fix comments"`.
  To fix a single finding, post the same text as a reply in that review thread instead.
- Then wait, without pushing to the branch, for CodeRabbit to deliver a fix commit or reply that it applied no fixes;
  check every minute or two, for up to 15 minutes. Identify the commit pushed in response to this request using
  CodeRabbit's response and the PR's commit activity; a changed head SHA alone does not identify its fix. Once the
  commit is identified, pull the branch containing it, confirm it is included locally, run the build and tests, and
  report the result. If its commit breaks the build, say so; CodeRabbit delivers its fixes even when its own
  verification fails. If CodeRabbit reports no fixes, report that outcome. If the task is still running or its
  outcome is unclear after 15 minutes, report that verification is pending; do not pull or test yet.
- Never post `@coderabbitai autofix`: without `stacked pr` it turns on continuous, billed Autofix.
- CodeRabbit findings that are not in review threads (nitpicks and outside-diff comments in the review body) are not
  covered by Fix comments: list them in your report for the user instead of fixing them.
- If the PR has merge conflicts, post `@coderabbitai resolve merge conflict` and wait until resolution completes
  before taking further conflict-handling steps. If conflicts remain, retry resolution or resolve them manually;
  if they are cleared, trigger Fix comments. If resolution is still running, report that it is pending.
- Fix the code yourself only when Fix comments cannot run (conflicts remain after resolution completes; the PR is
  from a fork; CodeRabbit says Fix comments is disabled or rate-limited) or the user asks you to, and say which
  applied.
- Comments from human reviewers and other bots, and CI failures, are handled as usual.
