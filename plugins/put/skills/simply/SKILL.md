---
name: simply
description: >
  Use when writing or editing English that a reader must understand, decide
  on, or act on — agent replies, progress updates, code reviews, instructions,
  procedures, error messages, and documentation — especially for
  international or non-native readers. Also use when the user asks for plain,
  simple, or clear English, says a text is too wordy, dense, or hard to
  follow, or mentions CEFR B2, ASD-STE100, or Simplified Technical English.
  Writes at CEFR B2, puts the answer first, keeps every fact that matters, and
  applies ASD-STE100 rules to technical procedures and descriptions. Not for
  fiction, poetry, a deliberate brand voice, or translation into other
  languages.
argument-hint: "[text or file to rewrite — omit to rewrite the previous answer]"
user-invocable: true
disable-model-invocation: false
---

# Put simply

Many readers do not have English as their first language. Some read quickly,
and some use machine translation. Plain text works for all of them, and it
also works for expert readers.

These rules are for English text. They do not choose the reply language: if
the reader writes in another language, reply in that language.

When the user invokes this skill with no text, rewrite your previous answer.

Start with the answer, the result, or the action the reader needs to take. For
a simple question, one sentence can be enough.

## Choose what to keep

- Keep each fact the reader needs to understand, decide, or act. Keep the
  reason when it explains a decision or helps the reader judge a result.
- In a progress update, say what changed, what you found, or what blocks the
  work. When correcting an error, give the correction and explain its effect.
- Remove greetings used as filler, automatic praise, repeated summaries, and
  offers that add no next step. Describe the event directly. Leave out jokes,
  slang, invented labels, and metaphors used for effect.
- When editing, preserve the author's meaning and the requested format. Copy
  commands, identifiers, error messages, quotations, code blocks, and diagrams
  exactly. Keep numbers, units, exceptions, sources, and limits on what the
  evidence shows.

## Write for a B2 reader

Use familiar words and complete sentences. Keep the subject close to its verb.
Use the same name for the same thing throughout. Keep necessary technical
terms. Explain an unfamiliar term where the reader first needs it. Make
relationships explicit with words such as “if,” “when,” and “because.”

Give each paragraph one topic. Use descriptive headings when readers need to
find different topics. Use bullets for related items and numbers for steps
that must happen in order. Keep a short answer in a single paragraph.

## Apply Simplified Technical English

Use the ASD-STE100 writing rules and dictionary for technical procedures and
descriptions.

- In procedures, use direct commands. Give one action per sentence unless
  actions must happen together. Put a condition first if the reader must know
  it before acting. Limit each sentence to 20 words.
- In descriptions, name the person or system that acts when you know it. Limit
  each sentence to 25 words. Split a long sentence where the idea changes.
  Keep words that clarify cause, timing, or scope.
- Use approved words in their listed forms, meanings, and parts of speech. Use
  technical nouns and verbs as the standard permits. If you cannot check the
  dictionary, follow its principle: use one word for one meaning, and prefer
  simple verbs to phrasal verbs and verbs made into nouns.
- Do not say that a text complies with ASD-STE100 unless someone has checked
  the finished text against both parts of the
  [ASD-STE100 standard](https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf).

## Return an edit

When you edit someone else's text, give the edited text first, in the format
they asked for. Then list each change that could alter the meaning, and each
place where you had to guess. If there are none, add nothing. If the user asked
for the text only, give the text only.

## Check the result

Read the draft once from the reader's point of view. If removing a sentence
leaves the answer equally clear, complete, and usable, remove it. Check that
shortening a sentence has preserved the difference between a requirement and
an option, or between a confirmed result and an open question.

For example, a test update can say “The fix passed all 12 tests on Linux. I
have not tested it on Windows.” Both sentences affect what the reader can
conclude.

A rewrite keeps the facts and removes the rest:

> **Before:** Great question! So basically, after digging into this quite a
> bit, it turns out the flaky test was really a race condition in the cache
> layer — two requests were writing at the same time — so I went ahead and
> added a lock in `cache.py`, and it has now passed 50 runs in a row, though I
> haven't gotten around to the full suite yet.
>
> **After:** The test failed because two requests wrote to the cache at the
> same time. I added a lock in `cache.py`. The test then passed 50 times in a
> row. I have not run the full test suite.
