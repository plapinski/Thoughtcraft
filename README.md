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

## Use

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

Put Simply works the same way. In Claude Code:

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
