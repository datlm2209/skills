---
name: tldr
description: Summarize an article (URL, pasted text, or local file) so you hold its whole argument without reading it again. Add free-form instructions after the source to steer the output, such as language or focus.
argument-hint: "<url | file | text> [instructions]"
disable-model-invocation: true
---

# TLDR

The user gives a source and, optionally, free-form instructions after it. The instructions take any shape; where they conflict with the rules below, follow the instructions.

The goal: a reader who finishes the summary holds the article's whole argument and remembers it, with no need to open the original. A summary about one fifth the length of a text can beat the full text for recall and inference (Reder & Anderson 1980), but only while it keeps the main claims together with the links between them. Every rule below protects that backbone.

## 1. Get the whole article

Fetch or read the source with the tools you have. Done when you hold the full text, from the title to the last section.

If you get none of it, or only part (paywall, page that needs JavaScript, failed fetch, truncated file), stop. Tell the user why, say how far you got, and ask them to paste the text. A summary of a partial article breaks the promise that the reader need not open the original.

## 2. Map the argument

Find the thesis, the top-level structure (problem and solution, comparison, cause and effect, sequence, or the author's own sections), and the chain of claims: which claim leads to which. Done when you can state the thesis in one or two sentences and name every major part.

## 3. Write the summary

Shape:
- One line with the title, the author if known, and the source.
- The thesis in one or two sentences.
- When the article has three or more major parts, a short map of them, so the reader has a frame to hang details on.
- The body, in the article's own order, with a heading for each major part and its structure named ("the problem", "three causes", "the trade-off").

Keep these stepping stones, because they are what readers recall:
- Every claim on the argument chain, with the connective that ties it to the next ("because", "so", "in contrast"). Claims off the chain fade; claims linked to many others stay.
- The why behind each claim: the author's reasoning or evidence. A precise reason raises recall; a bare claim does not.
- One concrete anchor per claim: an example, number, analogy, or case the author used. An abstract one-liner is short but forgettable.
- The author's key terms, bold at first use and worded the same way throughout.
- A few verbatim quotes the point turns on: a definition, a punchline, a line worth remembering. When the article's language differs from the output language, quote the original and add a translation.

Test every other detail: does it attach to a claim you kept? If yes, keep it. If no, drop it even when it is interesting, because unattached anecdotes and asides (seductive details) lower recall. Also drop lead-ins, restatements, hedging, previews of what comes next, and extra examples for a claim that already has its anchor.

Let the length follow from these rules, not from a ratio: as short as the summary can be while it still reads clearly on its own.

Report only the author's content. Add no opinion, critique, or gaps of your own, so the reader can trust that every idea is the author's.

Write in the language of the user's chat unless the instructions name another. Keep technical terms and proper names in their original form.

Done when every major part of the article appears in the summary and every detail in it ties to a kept claim.
