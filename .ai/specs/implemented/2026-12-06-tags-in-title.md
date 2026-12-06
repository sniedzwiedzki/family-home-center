# Event tags in the title

Date: 2026-12-06
Status: implemented (2026-12-06)

## Requirement (from the user)

The user connects the calendar to an AI client whose default Google Calendar connector cannot read extended properties, so it does not see which people, work or special mark an event has. Keep the tags in the event title in Google Calendar (option chosen from: description line, title, separate calendars, own connector).

## Decisions

- `draftToInput` writes every tag (selected people, typed `#tags`, the special mark, work) at the end of the title as `#tag`, in that order, without duplicates: `Basen #ola #praca`. It no longer writes the private property `fhcTags`; on an existing event it removes it and keeps any other private property, so an older event moves to title tags the first time it is saved.
- Reading is unchanged: `extractTags` reads both the property and the title, so events not saved again keep working.
- `draftFromEvent` turns people, the special mark and work into fields as before; any other tag (for example one written by the AI client) stays in the title field, so saving the event from the kiosk keeps it.
- The kiosk still shows titles without tags (`stripTitleTags` on chips); the assistant's messages (created, changed, delete question, deleted) strip them too.

## Testing

- Unit tests for the title on save (people, typed tags, special, work, none), dropping the property, keeping other tags on edit, and the assistant results.
- Future events already in the calendar are not rewritten by the app; a one-off migration is proposed to the user separately.
