# AI UX design

Status: shipped. Both parts under "Implementation order" are in the package. The behavior is described in `spec.md`
under "AI suggestions (optional)".

## Problems this design solved

Before this design:

1. AI text appeared in the field and looked like the tester's own text. There is no accept or reject per field, only the
   global Ctrl+Z, which is blocked while a request runs.
2. Waiting gives no feedback near the result: one footer line, no per-field state, no cancel, no elapsed time.
3. Too many controls with hidden rules: a footer button and a card button that treat keywords differently, provider and
   effort menus under the send buttons, auto-draft only in Project Settings.
4. Sending showed no preview: labels and the translation into the team language happened while a progress bar showed, and the
   ticket was never shown before it was sent.

The retry button shows a circular arrow. A middle dot separates the parts of a status line.

## Principles

- The AI never writes into a field. It suggests; the tester accepts. Accepting is a normal edit on the undo stack.
- Progress shows where the result will appear, and every running request can be cancelled.
- One place shows the AI state and holds its settings: the AI bar.
- Anything that leaves the machine is shown first (unless the tester turned the preview off).

## AI bar

One row at the top of the side panel, above the title. The footer keeps only save, show files and the send buttons.

| State | Text | Buttons |
|---|---|---|
| No provider set | AI off | Set up (opens Project Settings > ReproShot) |
| Ready, auto off | AI ready | Get suggestions, model chip |
| Running | Writing 3 boxes · 6 s (seconds count up) | Cancel, model chip |
| Suggestions open | 4 suggestions | Accept all, Discard all, model chip |
| Failed | Short cause, for example "API key rejected (HTTP 401)", "Rate limited, try again in a minute", "claude not found on PATH", "No answer after 180 s" | Settings, retry button (retry the same request) |

The full error stays in the Console. "Get suggestions" asks about every open field (empty or holding keywords) of every
box, plus title and description.

The model chip reads "haiku · low ▾" and opens a popover with provider, model, effort, "Automatic" on/off, the
session's request count and cost ("7 requests · 0.04 USD"; tokens where the provider reports no price) and a link to the
remaining settings. These are the same personal values as Project Settings; the footer menus go away.

## Suggestions

A suggestion belongs to one field: a box note, the title or the description.

- Empty field: the suggestion shows inside the field as dimmed text, like a placeholder. Below the field a small line
  reads "Tab accepts · Esc discards · retry button". Tab with the field focused accepts, typing a character discards and keeps
  the character, Esc discards. Clicking the dimmed text focuses the field.
- Field with keywords (the existing rule: under 40 characters, or no sentence end): the keywords stay in the field and
  the suggestion shows as a tinted block under it with Accept, Discard and ↻. Accept replaces the keywords.
- Field with written-out text: no suggestion.
- ↻ asks again for this field only. There is no free-text instruction; a tester who wants a different angle types
  keywords.
- A box where the model saw no problem shows "No clear problem seen here · Try again" under its note instead of a
  suggestion.
- A suggestion whose basis changed (the keywords were edited) is dropped, and the field shows ↻.
- Suggestions are stored per snapshot in `ai.json` next to `marks.json`, with the text they were based on, the model and
  the time, so reopening a snapshot shows them again without a request. A discarded suggestion is stored as discarded
  for that basis.
- Open suggestions are never part of `report.md`, exports or tickets.

While a request runs, each asked field shows a shimmer line in place of the suggestion, and the AI bar counts seconds.
Box edits and undo work normally during a request; an answer for a field that is no longer empty or no longer holds
the same keywords is dropped and logged.

## Triggers

Manual (always available when a provider is set): "Get suggestions" in the AI bar, the AI button in each frame header
of the Boxes list (that frame's boxes), and ↻ on a suggestion or a failed state. The AI button on each box card is
removed.

Automatic (personal setting, off by default, toggled in the model chip popover and Project Settings, key `ai.auto`):

- Opening another snapshot or the session header fills the one left behind when it has boxes, a box note, a title or a
  description. The fill is the export panel's Fill for that one snapshot: it writes an empty title and an empty
  description in the background and keeps any text. Nothing is asked while the tester draws or types.

Manual requests run one at a time; fields asked meanwhile are merged into the next request.

## Ticket preview

"Ask before sending" becomes "Preview before sending" (default on, same key). With it on, a send button opens a
preview window at once instead of the confirmation dialog. It shows what is sent:

- Target ("Send to GitHub · owner/repo") and host.
- Title, description and each box note as they will be sent, read-only. When the team language differs from the
  report's, the translated text appears as the AI delivers it, with "Show original" to compare. Corrections are made
  in the snapshot's own fields; the preview then asks again.
- The detected language and where it came from ("English, from recent tickets").
- Labels as chips: the marker label (fixed), the labels the AI picked (each removable with ×), and removed ones stay
  as struck chips that a click adds back.
- Files with sizes.
- When suggestions are still open: "2 open suggestions are not included" with Accept, which accepts them all and
  refreshes the preview.

Footer: a status line while the AI works ("Translating box 2 · 3 s"), "Send without AI" (sends as written, marker label
only), Cancel and Send. Send is enabled once the AI parts are done or failed; a failed part shows its cause and the
ticket is then sent as written for that part.

The AI calls for the preview run asynchronously, so the window stays responsive and Cancel stops them. Destinations
without AI (Discord, Slack, Webhook) show the same preview without language and labels.

With "Preview before sending" off, ReproShot sends without a preview: it picks labels and language while the cancelable progress bar shows,
then one result line naming the labels and the language.

## Out of scope

- Free-text instructions per suggestion.
- Editing the translated text in the preview.
- Adding labels the AI did not pick.
- Changes to the MCP server.

## Implementation order

1. Shipped: suggestions and the AI bar in the window (`ReproShotWindow.cs`, `AiDraft.cs`): suggestion store, ghost text and
   blocks, AI bar states, cancel, triggers, card AI button removed, footer menus moved into the chip.
2. Shipped: ticket preview (`Sinks/Sink.cs`, `Sinks/TicketLabels.cs`, the ticket part of `AiDraft.cs`, a new preview window):
   asynchronous label and language requests, preview window, setting renamed.
