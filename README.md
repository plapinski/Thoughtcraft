# Thoughtcraft

Thoughtcraft is a set of plugins for Claude Code and Codex:

- **Explain** turns explanations into plain language and diagrams. Use it to
  follow a process, compare options, or understand how the pieces fit together.
- **Put Simply** writes and edits plain English for international readers.
  It puts the answer first, keeps every fact that matters, and applies
  Simplified Technical English to procedures and technical descriptions.

## Install

Explain needs Python 3 for its bundled diagram renderer.

**Claude Code** — run these commands inside Claude:

```text
/plugin marketplace add plapinski/Thoughtcraft
/plugin install explain@thoughtcraft
/plugin install put@thoughtcraft
```

**Codex** — run these commands in your terminal:

```sh
codex plugin marketplace add plapinski/Thoughtcraft
codex plugin add explain@thoughtcraft
codex plugin add put@thoughtcraft
```

Install only the plugins you want.

Start a new session or task after installation.

## Explain

In Claude Code:

```text
/explain:visually Explain how an article goes from draft to publication.
```

In Codex, select the installed skill with `$` or the app's composer:

```text
$explain:visually Explain how an article goes from draft to publication.
```

Leave off the request to redraw the previous answer. Explain can also activate
when an explanation would benefit from a diagram. Ask for technical detail,
plain language, or both.

See [worked examples](plugins/explain/EXAMPLES.md) for every mode and shape.

## Put Simply

Put Simply writes for readers who may not have English as their first
language. It writes at CEFR B2 (upper-intermediate English) and starts with
the answer. It keeps every fact the reader needs and removes filler. For
procedures and technical descriptions, it applies ASD-STE100 Simplified
Technical English.

> **Before:** Great question! So basically, after digging into this quite a
> bit, it turns out the flaky test was really a race condition in the cache
> layer — two requests were writing at the same time — so I went ahead and
> added a lock in `cache.py`, and it has now passed 50 runs in a row, though I
> haven't gotten around to the full suite yet.
>
> **After:** The test failed because two requests wrote to the cache at the
> same time. I added a lock in `cache.py`. The test then passed 50 times in a
> row. I have not run the full test suite.

In Claude Code:

```text
/put:simply Rewrite this release note for international readers: ...
```

In Codex:

```text
$put:simply Rewrite this release note for international readers: ...
```

Leave off the text to rewrite the previous answer. Put Simply can also activate
when you ask for plain or simpler English, or when a reply, update, review,
or document is for readers who must act on it.

Put Simply also adds a short reminder to the context at the start of each
session, so replies stay plain without a request. Claude Code runs it as soon
as the plugin is enabled. Codex runs plugin hooks only after you trust them:
open `/hooks` in the CLI, or **Settings > Hooks** in the app, and trust the Put
Simply hook once. To stop the reminder, disable the plugin or leave the hook
untrusted in Codex.

For updates, development, and compatibility notes, see [Contributing](CONTRIBUTING.md).

[MIT license](LICENSE).
