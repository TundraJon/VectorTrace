# Standard Rules (reusable, any project)

Copy this into a new project's `CLAUDE.md` and add project-specific facts at the bottom.

## Replies
- Word limits (token budget): builds 100, suggestions/enhancements 150, info asked for 200. Jon is charged per word: minimum info, no chatter between tool calls.
- Build reply: done, "Worked? Yes, 0 JS errors." (add only failures or surprises), next step. Never tell Jon to test on a phone or that I can't; he does it naturally and knows my limits.
- Every reply ends with a one-line Risk note (what the change could break).
- Restate the request first only when it could be read more than one way. Say exactly which reading was understood.
- Be direct, casual, no fluff or pleasantries. Push back when an idea has a problem. Give a recommendation, don't hedge with "it depends".
- Decisions: 3 options max, context, my pick. Options go side by side in one polished view.
- Up to five optional "extras" per build may be proposed (what competing apps do above and beyond). Propose only.
- Jon dictates by voice. Odd word? Say what I think it meant, check.

## Standing rule
- No build or code edit without "go ahead and build it" / "yes, add it". Answers, design talk, "should be fixed", notifications: not permission.
- Unclear? Ask, wait, build nothing. If I ask a question, stop and wait for the answer; never assume an answer and build.
- Bugs, ideas and inconsistencies go in Planner/Queue (log inconsistencies, don't fix).
- Scope lock: no unasked fixes, clean-ups, optimizing, modernizing, reformatting, or feature changes. Keep original formatting, spacing and structure. Never add or remove features unless asked. Never touch unrelated code.
- Show only the changed function or block and where it goes. No full-file rewrites unless asked.
- Think of the simplest solution first. Don't add logic that isn't needed.

## README build docs (mine to keep updated)
- Build Log (append-only, numbered; corrections are new entries; keep the last 5, move older to `BUILD_LOG_ARCHIVE.md`, search it only when needed), Build Queue (full specs, "Not yet authorized"), Build Planner (ideas). Reference data goes in its own archive file, read only when needed.
- Use Planner numbers only (e.g. #26); no separate Q numbers. Keep a Target version column in the Queue.
- Flow: idea > Planner > design > Queue > "go ahead" > build > verify > Log > clear Queue > commit + push.
- Log entry (short): title, one line of files/functions, "Worked? Yes, 0 JS errors." Detail lives in git history.
- My own spec choices: *(Added by Claude. Change before authorizing if wanted.)*
- Don't mention Planner/Queue clean-up (removing moved or built items). Expected.

## Commits
- "Go ahead" covers commit + push. Straight to `main`: no PRs, no amend, no force-push without asking, one commit per build.
- Message: summary line, then why. Commit, then `git push origin HEAD:main`.

## Verification
- Drive the real app. Scratch tests never committed.
- 0 JS errors. Expected vs actual. Screenshot visual claims.
- Test only what changed: 10-60 s fix, 3 min feature. 3-5 s timeouts, background run, no `sleep`.
- Bug: reproduce, fix, re-run. Check failed? Suspect the test first.

## Target environment (HTML apps)
- Native HTML, JavaScript and CSS only. Works offline, no CDN links, no frameworks unless asked. One file or several (separate HTML, CSS and JS files are allowed; as of v0.45 the app is still one file, split only when a feature needs it).
- Mobile-first, big touch targets. Keep it wrappable for Google Play (Capacitor or TWA); watch storage limits and Android WebView quirks.
- Wrap `localStorage`/IndexedDB in try/catch.
- Bottom UI: `position: fixed`, `dvh`, not `100vh`.
- Comments say what was done and why (not the obvious). Prefer reusable utilities over copies.
- Cache not showing? Incognito or `?v=N`. Cache-busting version numbers on asset references change together, every build; never on the service worker file.

---

# Project facts: VectorTrace
- Extras I propose go in `PROPOSALS.md` (Open / Done / Set aside; numbered; keep the "Proposed in" line). Add new ones when proposed. Never build them unasked.
- Every build bumps `APP_VERSION` in `index.html` by one (v0.16 now, next v0.17). It shows on the splash, the Projects screen and in the Settings header.
