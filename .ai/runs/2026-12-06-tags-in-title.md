# Event tags in the title

Date: 2026-12-06

## Goal

Make the tags of an event visible to an AI client that reads Google Calendar through a connector without extended properties, by writing them into the title.

## Spec

`.ai/specs/implemented/2026-12-06-tags-in-title.md`

## Steps and decisions

1. Branch `tags-in-title` from `main` after PR #26 was merged.
2. `draftToInput` appends `#tags` to the title and drops `fhcTags` (other private properties stay). Reading still accepts both, so nothing breaks for events that are not saved again.
3. `draftFromEvent` keeps tags that are not people, the special mark or work in the title field, so the kiosk does not drop tags written by another app when it saves an event.
4. Assistant messages strip the tags from titles.
5. README (columns section and Google "How it behaves") updated.

## Files changed

- `src/calendar/eventDraft.ts`, `src/assistant/toolExecutor.ts`, `src/assistant/AssistantDialog.tsx`, `src/assistant/useAssistant.ts`
- Tests: `eventDraft.test.ts`, `EventDialog.test.tsx`, `CalendarView.test.tsx`, `toolExecutor.test.ts`
- `README.md`, spec, this log

## Verification

- `npm run lint` clean; `npm test` 697 passed, coverage 100% statements, branches, functions and lines; `npm run build` succeeded.
- `npm run test:integration` not run locally (no Chrome for agent-browser on this machine); CI runs it. The chips and the assistant messages strip tags, so its title checks are unaffected.

## Open issues

- Events already in the calendar keep their hidden tags until they are saved again; a one-off migration of future events was proposed to the user.
