# lawnchair-custom: notes for Claude

Read README.md first. Pushes to the default branch need the owner's go-ahead; commit messages end with the Co-Authored-By / Claude-Session lines.
# How the owner works (always)

- "main" / "push" / "live" means push to the live branch (app: master, sites: main) now;
  "main all" means every repo that changed. Nothing goes live without that word. "Save but don't
  push" / "check tomorrow" means keep it on a branch.
- Verify, never guess: check the code, docs or run it before answering, and say what you
  checked. "Are you sure?" means re-check, not reassure.
- Show before shipping anything visible: real screenshots of the actual app or site (never a
  sketch), at phone size, matching the existing colours and theme.
- "Plan", "just planning" or "explain" means no code changes. Keep explanations short and plain;
  answer numbered questions with the same numbers.
- "Run N agents" means parallel subagents on exactly the scope given (e.g. only what changed);
  report their findings checked, not guessed.
- Big jobs (many files, every language, stress tests, broad research): first ask the owner
  "Do you want me to use a workflow (ultracode) / deploy N agents for this?", with a rough idea
  of the extra cost. Never start one unasked; for small jobs just do the work.
- Keep a list of tests/reminders the owner still has to do, and remind until they confirm done.
- Always update the tests in the same piece of work whenever behaviour, defaults, timings or
  wording change, so the tests always match the app as it is now. Never leave a test failing
  because it is out of date; never weaken a test to make it pass.

# Owner decisions: record them, and tell the owner (always)

- Before suggesting features, fixes or "flaws", read docs/DECISIONS.md, and never re-suggest
  something listed there.
- When the owner makes a lasting decision (rejects or drops something, accepts a known flaw, says
  "ignore" / "no need", changes a test, or changes how something is shown), add a dated line to
  docs/DECISIONS.md in the same piece of work, and say so in the reply: "Recorded: ...".
- Keep this file short: it loads in every chat. Long notes belong in docs/.
