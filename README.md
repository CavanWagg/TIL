# TIL

A collection of small, tested techniques and browser tools. Each entry records
one useful result that can be found and reused later.

Inspired by Simon Willison's
[Hoard things you know how to do](https://simonwillison.net/guides/agentic-engineering-patterns/hoard-things-you-know-how-to-do/).

## Entries

| Date | Entry | Tool source | Topics |
| --- | --- | --- | --- |
| 2026-12-11 | [Check React memoization across a parent render](notes/check-react-memoization.md) | — | React, memoization, React DevTools, Object.is, JavaScript |
| 2026-12-11 | [Compare JSON values](notes/compare-json-values.md) | [JSON comparison tool](docs/tools/json-diff.html) | JSON, JavaScript, browser |

The tool link above opens the source on GitHub. Use the local preview to run it.
After GitHub Pages is enabled, the [website](https://cavanwagg.github.io/TIL/)
will provide runnable links.

## Structure

```text
AGENTS.md                  Instructions for agents that add or change entries
notes/<topic>.md           Markdown notes with evidence and limits
docs/index.html            Website index
docs/tools/<tool>.html     Standalone tools with embedded CSS and JavaScript
docs/.nojekyll             Serve the website as plain static files
LICENSE                   MIT license for original code and notes
```

A note can exist without a tool. Add a related note when a tool has behavior or
limits that need an explanation. Keep one subject per entry.

## Run locally

Open `docs/tools/json-diff.html` directly in a browser. The example works offline
and does not need installation, a build, or an account.

To preview the full website, run this command from the repository root:

```sh
python3 -m http.server 8000 --directory docs --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/>. Use `Ctrl+C` to stop the server.

## Add an entry

Follow [AGENTS.md](AGENTS.md). Search for an existing example first, add or update
the entry, verify its behavior, and update both indexes. Each note must record
what was checked and any known limits. Do not mark an untested result as verified.

## Publish with GitHub Pages

The files are ready for GitHub Pages. Publication has not been configured by
this repository setup.

1. Commit and push the files when ready.
2. In the repository, open **Settings > Pages**.
3. Select **Deploy from a branch**, the `main` branch, and the `/docs` folder.
4. Save the settings and wait for the Pages deployment to finish.
5. Check the [website](https://cavanwagg.github.io/TIL/) and its tool links.

See [GitHub's publishing source instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
No build workflow is needed for this layout. Recheck these settings if the
default branch changes.

## License

The [MIT license](LICENSE) covers the original code and notes in this repository.
Each standalone tool includes the full license notice so it remains available
in a downloaded copy. Keep separate notices for any third-party material.
