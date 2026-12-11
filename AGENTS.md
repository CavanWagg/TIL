# Agent instructions

## Purpose and scope

This repository collects reusable techniques, TIL notes, and small browser tools.
Each entry must show one useful result and explain how to verify it. Prefer a
small working example over an application framework.

Use ASD-STE100 Simplified Technical English. Use a neutral technical register.
State actions and results directly. Do not use conversational filler or
first-person pronouns. Report only checks that were performed.

## Before a change

1. Read `README.md` and these instructions.
2. Check `git status --short`. Preserve unrelated work.
3. Search `notes/`, `docs/tools/`, and both indexes with `rg` for related work.
4. Update an existing entry when it covers the same problem. Create an entry
   when the subject is distinct.

## Files and names

- Put notes in `notes/<descriptive-kebab-case-name>.md`.
- Put tools in `docs/tools/<descriptive-kebab-case-name>.html`.
- Keep filenames and URLs stable. Update incoming links if a move is necessary.
- Use `notes/compare-json-values.md` and `docs/tools/json-diff.html` as examples.
- A note does not require a tool. A tool should have a related note when its
  method or limits need an explanation.
- Add each entry to the table in `README.md` and the list in `docs/index.html`.
  Use the date of creation in `YYYY-MM-DD` format, a useful description, and
  searchable topics. Put new entries first.
- The site index must link to the note. For a tool, also link to the runnable
  page and its source. Link Markdown notes to their GitHub pages; they are not
  published from `docs/`.

## Note format

Use this structure. Remove the tool link for a note that has no tool.

```markdown
# A specific technique or result

Date: YYYY-MM-DD
Topics: topic, topic

## Problem

State the input, the required result, and when the technique is useful.

## Technique

Explain the method. Include the smallest useful command or code example.
Link to the [tool](../docs/tools/tool-name.html) when applicable.

## Verification

Record the date, environment, exact commands or browser steps, and observed
results. Distinguish completed checks from checks that remain to be done.

## Limits

State important assumptions, unsupported inputs, and resource or network needs.

## Sources

Link primary references and any examples used. State the origin of copied code.
```

## HTML tool requirements

- Solve one specific problem in a single HTML file. Embed CSS and JavaScript.
  Do not add a package manager, build step, framework, or shared asset unless
  the task requires it.
- Use browser APIs before external libraries. State dependencies and network
  requests on the page and in the note. Keep offline tools free of remote fonts,
  analytics, CDN assets, and other network requirements.
- Keep input local by default. Do not send, store, or log user data unless the
  requested function requires it and the page explains the behavior.
- Include a title, short instructions, sample input, clear output, and useful
  error messages. Label inputs. Support keyboard use, visible focus, readable
  contrast, and narrow screens. Announce result status to assistive technology.
- Treat input as data. Use `textContent` or equivalent safe rendering for user
  content. Do not use `eval` or insert user input with `innerHTML`.
- Use relative links within `docs/` so the site works under the `/TIL/` prefix
  and in a local preview. Tools must also work when opened directly where their
  browser APIs permit it. State any HTTP requirement.
- Copy the full root `LICENSE` into an HTML comment in every standalone tool.
  Preserve third-party notices and identify external code sources.
- Keep `docs/.nojekyll` in place. Do not add generated output or credentials.

## Verification before completion

1. Run the documented command or code for a note. Check that it produces the
   stated result. If the environment prevents a check, state that limit.
2. For a tool, open the page in a browser. Check the sample, a normal input, an
   empty or invalid input, and important edge cases. Check keyboard operation,
   a narrow viewport, and the browser console.
3. For offline tools, check direct file use and confirm that the tool does not
   make network requests. Also check links through the local preview server.
4. Add automated checks when they protect meaningful behavior. A basic static
   entry does not need a test framework. Do not add dependencies only to check
   links or formatting.
5. Record completed checks and known limits in the note. Update both indexes.
6. Review `git diff --check`, `git diff`, and `git status --short`. Confirm that
   the entry, indexes, links, and license notices agree.

## Git and publication

- Adding an entry authorizes local file changes and checks. Commit, push, change
  repository settings, or publish only when the user requests those actions.
- If a new branch is needed, use the `codex/` prefix unless instructed otherwise.
- GitHub Pages uses `main` and `/docs`; see `README.md` for initial setup.
- When publication is requested, check deployment status and the live entry
  after the push. Do not report a URL as deployed based only on a local check.
- Finish with the changed files, completed checks, and any remaining limits.
