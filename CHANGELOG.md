# @thomasfosterau/effect-ical

## 0.2.0

### Minor Changes

- 986a2f3: **Breaking:** the builders report a missing property in their types instead of throwing.
  
  - `build()` of an event or a calendar returns a `Result` with a `BuildError`. The new `buildUnsafe()` returns the value and throws, as `build()` did.
  - `CalendarBuilder.event(fn)` no longer throws for an event without a `dtstart`. The calendar's `build()` fails with that error.
  - `toICalEffect()` can fail with a `BuildError`. Before, it threw.
  - An event from a builder has the type `BuiltEvent`, in which `dtstart` is always there.
  - `build()` of a to-do is unchanged, because it cannot fail.
  
  To migrate, handle the `Result` (for example with `Effect.fromResult(builder.build())`), or call `buildUnsafe()` where you know that the value is complete.
- 6b7b258: Add `CalDav`, a CalDAV client on top of `WebDav`: `listCalendars`, `makeCalendar` and `updateCalendar`; `getObject`, `getObjects`, `queryObjects` and `freeBusy`; `createObject` and `updateObject`, which never replace an object that has changed; and `splitByUid`, which splits an exported calendar into the objects a server stores. It is only at its own subpath, `@thomasfosterau/effect-ical/CalDav`, and needs the optional peer `@thomasfosterau/effect-xml`.
  
  `DavXml` gains `calendarDescription`, `calendarOrder` and `calendarTimezone`.
- 965802b: Add scheduling to `CalDav` (RFC 6638): `availability` asks the server when people are busy, `updateParticipation` stores an attendee's answer unless the organizer has changed the event, and `deliveries` and `setDelivery` read and set who sends the messages. Objects have their `scheduleTag`. `DavXml` has `scheduleTag` and `parseScheduleResponse`.
- e95cb52: Add `CalendarFeed`, at its own subpath: `respond` answers a route of `effect/http` with a calendar that others can subscribe to, or with `304 Not Modified`.
- 1f3db76: Add `CardDav`, a CardDAV client on top of `WebDav`: `listAddressBooks`, `makeAddressBook` and `updateAddressBook`; `getCard`, `getCards` and `queryCards`; `createCard` and `updateCard`, which never replace a card that has changed and write the vCard version the server takes. It is only at its own subpath, `@thomasfosterau/effect-ical/CardDav`, and needs the optional peer `@thomasfosterau/effect-xml`.
  
  `DavXml` gains `addressBookDescription`, `supportedAddressData` and `maxResourceSize`, and `WebDav` gains `normalizeUrl` and `resolveUrl`.
- 8f0572d: Add `Conformance`, opt-in checks of a calendar against RFC 5545 (and RFC 4791 for a CalDAV resource) and of a contact card against RFC 6350. `Conformance.validate` and `Conformance.validateCard` list the issues; `Conformance.orFail` fails when one is an error.
- 8f4f790: Add `DavAuth`, sign-in for WebDAV servers as transforms of the `HttpClient` of `effect/http`: `basic`, `bearer` (with a refresh after a 401) and `digest`. Each signs in only to the hosts you name, over HTTPS unless you name an `http://` origin. It is only at its own subpath, `@thomasfosterau/effect-ical/DavAuth`.
- ddd0f7a: Add `DavDiscovery`: `discover("me@example.com", { service: "caldav" })` finds a user's calendars or address books through DNS and `/.well-known/` (RFC 6764), the user's principal and its home sets. DNS lookups need a `DnsResolver` (`nodeResolver` makes one from `node:dns/promises`); a host outside the domain is refused unless you trust it.
  
  It is only at its own subpath, `@thomasfosterau/effect-ical/DavDiscovery`, and needs the optional peer `@thomasfosterau/effect-xml`. `WebDav` also has `resolveUrl`, and `DavXml` has the properties `calendarUserAddresses`, `scheduleInbox` and `scheduleOutbox`.
- b9bf5db: Add `DavLock`, at its own subpath: `withLock` runs a program while it has a lock on a WebDAV resource, refreshes the lock, and gives it back. `WebDav` fails with `DavLocked` for status 423. `CalDav.searchPrincipals` finds people on the server. `DavXml` reads `owner`, `acl`, `principalCollections` and `lockDiscovery`.
- 1027b7a: Add `DavServer`, a CalDAV and CardDAV server for a route of `effect/http`, and `DavStorage`, the service where it keeps calendars and address books, with one in memory (`DavStorage.layerMemory`). It makes and changes collections, stores objects with ETags after checking them, and answers searches, busy times, multigets and `sync-collection`. They are only at their own subpaths, `@thomasfosterau/effect-ical/DavServer` and `@thomasfosterau/effect-ical/DavStorage`, and need the optional peer `@thomasfosterau/effect-xml`.
- ca151b3: Add `DavSync`, which keeps a copy of a calendar or address book up to date. `sync` gives a stream of batches, each with what changed, what is gone and the state to store. It uses `sync-collection` (RFC 6578) and falls back to a full list when the token has expired, or to comparing ETags where the server does not have it. `WebDav` gains `normalizeUrl`, a key for URLs, and `resolveUrl`.
  
  It is only at its own subpath, `@thomasfosterau/effect-ical/DavSync`, and needs the optional peer `@thomasfosterau/effect-xml`.
- 363f570: Add `DavXml`, the XML bodies of WebDAV, CalDAV, CardDAV and collection sync: `parseMultistatus` and `parseError` read responses, `propfind`, `propertyUpdate`, `mkcol`, `mkcalendar` and the `REPORT` writers write requests, and `readProperty` decodes common properties (`getEtag`, `resourceType`, `calendarHomeSet`, …). It does no I/O.
  
  It is only at its own subpath, `@thomasfosterau/effect-ical/DavXml`, and needs `@thomasfosterau/effect-xml`, a new **optional** peer dependency. If you do not import it, you need not install anything.
- 8ddfaa6: Add `FreeBusy`: the periods that the events of a calendar make someone busy (`FreeBusy.fromCalendar`), put together with `FreeBusy.merge`, and `VFREEBUSY` components made from periods and read (`FreeBusy.make`, `FreeBusy.read`).
- fe9e223: Add `Itip`, scheduling messages (iTIP): `request`, `cancel`, `publish`, `add` and `declineCounter` for an organizer, `reply`, `counter` and `refresh` for an attendee, `apply`, which puts a received message into the stored object, and `toMime`, the part of an email that carries one.
- 06e6659: Add `JCal` and `JCard`, which write and read calendars as jCal (RFC 7265) and cards as jCard (RFC 7095). Unknown properties, parameters and components are kept.
- e6c6140: Keep every line of a property that repeats. When a component repeats a property that the model holds once, such as `DESCRIPTION` in a `VJOURNAL`, `TZNAME`, or `ATTACH` in an alarm, the field now holds the first line with a value, and the others are in `extra`. Before, the field held the last line and the others were lost.
  
  `Conformance.validate` now reports a typed property that repeats when RFC 5545 forbids it.
- ba5a86f: Add `Recurrence.occurrences`: a stream of when a calendar's events, to-dos and journal entries happen between two instants, with recurrence rules, extra and excluded dates and changed occurrences worked out. `TimeZone.zoneOf` gives the zone that a date-time is in.
- 8515cf8: Read names in any case, and make `Calendar.decode` read what `parse` reads.
  
  - Component names are case-insensitive, as RFC 5545 says. `BEGIN:vevent` … `END:VEVENT` is now an event; before, it was dropped or kept as an unknown component. The name of an unknown component is upper-cased, as property names are.
  - `Calendar.decode` uses the root parser instead of its own line reader. It now handles folded lines, parameters (`NAME;LANGUAGE=en:Team`), escaped text and lower-case names, and no longer takes an event's `DESCRIPTION` for the calendar's.
  - `Calendar.decode` now fails where `parse` does: on a missing `VERSION`, a line without a `:`, or a calendar that is never closed. Error messages are the parser's. A `CALSCALE` other than `GREGORIAN` is a `ParseError` instead of a defect, and `gregorian` in any case is accepted.
  - Parsing is a little faster: looking up a property name no longer scans a list.
- 2d4cdcd: **Breaking (types only):** make the properties optional that `parse` does not check. The types promised them, but a file may lack them, so code that trusted the types could crash.
  
  - `VEvent.dtstart`
  - `VFreeBusy.dtstart` and `VFreeBusy.dtend`
  - `VTimezone.tzid`, and the `dtstart`, `tzoffsetfrom` and `tzoffsetto` of an `Observance`
  - `VAlarm.action` and `VAlarm.trigger`
  
  They also promised that `status`, `class`, `transp` and the `action` of an alarm are one of the values of RFC 5545. These can now be any string, and editors still suggest the known ones.
  
  What the parser returns and the encoder writes is unchanged. `TimeZone.fromVTimezone` now fails for a definition without a `TZID`.
  
  To migrate, handle `undefined` where you read one of the optional properties, and any other string where you pass one of those values on as its narrow type. `Conformance` says what a calendar lacks.
- 212a3c5: Give `ParseError` a `reason`, so that code can tell a missing `VERSION` from a line that is not a content line without reading the message. It is one of `NoCalendar`, `UnclosedCalendar`, `InvalidLine`, `TooDeep`, `MissingVersion`, `UnsupportedVersion`, `MissingProdid`, `UnsupportedCalscale` and `InvalidJson`.
  
  **Breaking** only for code that makes a `ParseError` itself: `reason` is required.
- 4e0a501: Add `parseStream` and `VCard.parseStream`, which parse a `Stream` of text and emit each component or card as soon as it is complete.
  
  Only the component or card being read is held in memory, so a feed or an address book of any size can be read.
  
  - `parseStream` emits `CalendarPart`s: the calendar's own properties (`Calendar`), a component of a type the model has a list for (`Component`), or any other component (`Unknown`). They hold what `parse` returns for the same text, except that `VERSION` and `PRODID` must come before the first component.
  - `VCard.parseStream` emits the cards that `VCard.parse` returns.
- e234688: Reading and writing vCard 3.0 understands `X-APPLE-OMIT-YEAR`: a birthday without a year is `BDAY:--0502` in the model, not one in 1604, and is written to 3.0 as Apple does. `TimeZone.named` knows `tzone://Microsoft/Utc`, which Exchange writes for UTC.
- 6f4ff7c: Add `Recurrence`: `Recurrence.dates(rule, start)` is a stream of the dates that a recurrence rule gives, of the same type as `start` and worked out as you read them.
- 215e292: Stop a line break in a value from adding content lines to the output. Before, a `summary`, `url` or `organizer` taken from user input could add attendees or whole events to an invite.
  
  - `Calendar.encode`, `Event.encode` and `Todo.encode` escape TEXT values and fold long lines, as the root `encode` does. They also write every property that is set: `Event.encode` left out `RDATE` and `EXDATE`, and `Calendar.encode` wrote only a few properties of each event and to-do. `Calendar.encode` now writes them in the root encoder's order.
  - Every encoder refuses a line break in a value that is not TEXT (`URL`, `ORGANIZER`, `TEL`, dates, `extra` lines), and a line break or delimiter in a property, parameter, group or component name. `encode`, `encodeResult` and `encodeSync` report an `EncodeError`, `VCard.encode` a `VCardEncodeError`.
  - `CRLF` and a lone `CR` in a TEXT or parameter value are written as one escaped newline. Before, the `CR` was written raw.
  - Folding is much faster on long lines; its output is unchanged.
  
  If you escaped values yourself before passing them to the pipeable encoders, stop: they would now be escaped twice.
- 0855841: Read and write every TEXT property as TEXT.
  
  `UID`, `PRODID`, `TZID`, `VERSION`, `CALSCALE`, `METHOD`, `ACTION`, `STATUS` and `CLASS` are now unescaped when read and escaped when written, as `SUMMARY` and the others already were.
  
  - A `VTIMEZONE` with `TZID:Canberra\, Melbourne` now has the `tzid` `Canberra, Melbourne`, the same text as the `TZID` parameter that refers to it.
  - A `UID` that holds a comma or a semicolon reads as the application wrote it.
  - Pass these values without escapes: a value that you escaped yourself is now escaped twice.
  - A line break in one of them is written as `\n` instead of failing with an `EncodeError`.
- c45c30e: Add `TimeZone`, which finds what a `TZID` means: `TimeZone.toUtc` gives the instant of a `Value.DateTime` and `TimeZone.fromUtc` the wall-clock time of an instant. A `TZID` is looked up in the calendar's own `VTIMEZONE`s (`TimeZone.withCalendar`), then by its IANA or Windows name.
- ad57c2c: **Breaking:** report a value that is not safe to write as a typed error everywhere. A line break in a `url` or an `organizer` is what bad form input looks like, so it should be in the type.
  
  - `Event.encode`, `Todo.encode` and `Calendar.encode` fail with an `EncodeError`. Before, their type had no error.
  - `ContentLine.format` returns a `Result<string, ContentLineError>`. Before, it returned the string.
  
  To migrate, handle `EncodeError` (for example with `Effect.catchTag("EncodeError", …)`, or `Effect.orDie` for values you trust), and read the text of `ContentLine.format(line)` with `Result.match`, or with `Result.getOrThrow` for a line you trust.
- 027d57f: Type the rest of RFC 5545 and RFC 7986: `SEQUENCE`, `CREATED`, `LAST-MODIFIED`, `RECURRENCE-ID`, `RELATED-TO`, `ATTACH`, `COMMENT`, `CONTACT`, `REQUEST-STATUS`, `COLOR` and `IMAGE` on events, to-dos and journal entries; `TRANSP`, `GEO`, `RESOURCES` and `CONFERENCE`; the properties to-dos, journal entries, free/busy, time zone observances and alarms lacked; and the RFC 7986 properties of a calendar. The builders and the `Event`, `Todo` and `Calendar` modules have setters for them.
  
  **What the parser returns for these properties changes:**
  
  - They leave `extra`. A property is in its field or in `extra`, never both.
  - `event["recurrence-id"]`, `["related-to"]`, `["request-status"]` and `calendar.extra`'s `REFRESH-INTERVAL` are now `recurid`, `related`, `rstatus` and `refresh`.
  - `attach` (but not an alarm's), `comment` (all but a time zone's), `contact` (but not free/busy's), `related`, `rstatus`, `image`, `conference` and `resources` are arrays.
  - `geo` is `{ lat, lon }` and `freebusy` an array of `{ type, periods }`, as their types always said. A malformed one stays in `extra`.
  - An untyped property named like a field of the model (`ALARMS`, `COMPONENTS`) no longer fills that field.
  
  The encoder adds the `VALUE` parameter RFC 7986 requires on `IMAGE`, `CONFERENCE`, `SOURCE` and `REFRESH-INTERVAL` when a component's `parameters` do not give one.
- 2523e08: Add `Value`, the value types of RFC 5545 §3.3 as Effect Schemas: dates, date-times, durations, periods, UTC offsets, recurrence rules, booleans, integers and floats. It is also at its own subpath, `@thomasfosterau/effect-ical/Value`.
  
  - `Value.readDates(event, "DTSTART")` reads a date property with its `TZID` and `VALUE`, and `Value.read` any other property with a schema. A `ValueError` names the property and the text that failed.
  - `Value.formatDate` gives the text and parameters to write a date with.
  - `Value.DateAndOrTimeFromString`, `Value.TimestampFromString` and `Value.LanguageTag` cover the types that only vCard has, such as a `BDAY` of `--0412`.
  - The object model does not change: it keeps every value as text.
  
  `Conformance.validate` now also reports a date that does not exist, such as 30 February.
- e9775cb: `VCard.parse` and `VCard.parseResult` read vCard 3.0 and 2.1 cards, which failed before, into the vCard 4.0 model. The new optional `sourceVersion` field says which version a card was read from.
- d749959: `VCard.encode` and `VCard.encodeResult` take `{ version: "3.0" }` to write vCard 3.0. Without it they write vCard 4.0 as before.
- 00cbb8e: Add `WebDav`, a WebDAV client as an Effect service: `propfind`, `proppatch`, `report`, `mkcol`, `get`, `put`, `delete`, `copy`, `move`, `options`, and `execute` for any other method. It sends its requests with the `HttpClient` you provide, fails with an error for each kind of refusal (`DavNotFound`, `DavPreconditionFailed`, …), and has `isSameUrl` to compare URLs however they are percent-encoded.
  
  It is only at its own subpath, `@thomasfosterau/effect-ical/WebDav`, and needs the optional peer `@thomasfosterau/effect-xml`.
- 40e6c28: Add `TimeZone.addVTimezones`, which gives a calendar a `VTIMEZONE` for each `TZID` that it uses and does not define, and `TimeZone.toVTimezone`, which makes one from the offsets of a zone.

## 0.1.2

### Patch Changes

- f7e116d: Fix three parser and encoder bugs found by fuzzing:
  
  - Parsing takes linear time when components are not closed. A calendar of a few hundred bytes with nested unclosed components could take minutes.
  - Components nested more than 100 levels deep fail with a `ParseError` instead of overflowing the stack.
  - Encoding a parsed component that lacks a required property (an event without `DTSTART`) leaves the property out instead of writing `DTSTART:undefined`.

## 0.1.1

### Patch Changes

- 259f2ca: Add the `./Calendar`, `./ContentLine`, `./Event`, `./Todo` and `./VCard` subpath exports.

## 0.1.0

### Minor Changes

- 2a37176: Brand the `Calendar`, `Event` and `Todo` Schema classes and the `ParseError`, `EncodeError` and `BuildError` error classes. A structurally compatible plain object no longer type-checks where an instance is expected (for example `Calendar.withEvent({ component: "VEVENT", dtstart: "…" })`): build values with `make`, the setters, `new Event.Event(…)` or decoding. Runtime behaviour is unchanged.
- 1cda09f: Add `ContentLine`, the content-line layer iCalendar shares with vCard (#21): `unfold`, `parse` / `parseAll` (group, upper-cased name, parameters with quoted and RFC 6868 caret-encoded values, verbatim value), `format` / `fold`, `getParameter`, and the TEXT helpers `escapeText`, `unescapeText` and `splitValue`. Failures are a new `ContentLineError`.
  
  All parsing is now done with `@thomasfosterau/effect-parse` grammars, replacing the regexes and `indexOf` / `split` code: the content lines, the iCalendar parser's line splitting and numeric properties, and `Calendar.decode`. Output is unchanged (the golden corpus, plus a differential fuzz against the previous code) with one exception: a numeric property (`PRIORITY`, `PERCENT-COMPLETE`, `REPEAT`, `SEQUENCE`) whose leading integer exceeds `Number.MAX_SAFE_INTEGER` now stays text. Before, it was an imprecise number.
- 9ff8f63: Move to Effect 4 (`effect` peer `>=4.0.0-rc.118`) and an ESM-only build.
  
  - `parseEither` is replaced by `parseResult`, returning an Effect 4 `Result`; `encodeResult` is new. `parse` and `encode` stay Effects and now run their work when the Effect runs.
  - `ParseError`, `EncodeError` and the new `BuildError` are `Schema.TaggedError` classes (constructed as `new ParseError({ message })`). `encodeSync` throws the `EncodeError` itself, the builders throw `BuildError`, and `Calendar.decode` fails with `ParseError` instead of a bare `Error`; every message is unchanged.
  - `Calendar.withEvent` / `Calendar.withTodo` take `Event` / `Todo` values (they took `any`), and `Calendar.events` / `Calendar.todos` are typed accordingly; `Calendar.encode`, `Event.encode` and `Todo.encode` no longer declare an error channel.
  - The CommonJS build is dropped.
  - Every export has a doc comment, and the README documents the whole API.
- 68ac5f3: Raise the `@thomasfosterau/effect-parse` peer from `^0.2.0` to `^0.4.1`, the line the sibling libraries (effect-xml, effect-time) align on, so one copy serves all of them (#47). Parsing output is unchanged.
- 16234d6: Scan content lines with a compiled `@thomasfosterau/effect-parse` grammar (#7). Parsing output and every error message are unchanged; the line stage runs about 1.8× faster.
  
  - `@thomasfosterau/effect-parse` `^0.2.0` is a new peer dependency, and the `effect` peer floor rises from `>=4.0.0-rc.118` to `^4.0.0`, the range effect-parse peers on.
  - `ParseError` gains optional `line` and `column` fields (1-based): set for a line without `:` (where that line starts) and for an unclosed component (its `BEGIN` line).
- ba44af9: Keep property parameters (#22). Every component (and each `STANDARD` / `DAYLIGHT` observance, now the exported `Observance` type) gains an optional `parameters: FieldParameters`, the parameters of its typed fields keyed by field name, one list per content line: `event.parameters?.dtstart?.[0]` holds `DTSTART`'s `TZID` or `VALUE=DATE`, and `event.parameters?.attendee?.[i]` the `i`-th attendee's `CN`, `PARTSTAT`, …. The encoder writes them back, so `encode(parse(text))` keeps them. Existing fields are unchanged.
  
  The parser now reads each line with `ContentLine.parse`, so a quoted `:` inside a parameter value (`ORGANIZER;CN="Room: 4":mailto:…`) stays in the parameter instead of ending up in the value. A line `ContentLine.parse` rejects (an unterminated quote) is read as before, without parameters.
- e931d6b: Round-trip unknown properties and components losslessly (#24). Every component gains optional `extra` (the properties it does not type, such as `X-WR-CALNAME`, `SEQUENCE`, `CREATED`, `TRANSP`, `GEO` and `FREEBUSY`, as `ContentLine` values in their original order with raw values and parameters) and `components` (sub-components of a type it does not hold, such as `VAVAILABILITY` or `X-` components, verbatim as the new `UnknownComponent` type). The encoder writes both back, so `encode(parse(text))` keeps every line. The lower-cased untyped fields the parser already produced stay as they were.
  
  The encoder now writes `geo` and `freebusy` only when they hold the structures the model types. Before, encoding a parsed event with `GEO` wrote `GEO:undefined;undefined`, and a parsed `VFREEBUSY` with `FREEBUSY` threw.
- 227830c: The pipeable setters of `Calendar`, `Event` and `Todo` (`Event.withUid`, `Todo.withDue`, `Calendar.withEvent`, …) now return instances of the Schema class, built with its constructor, instead of prototype-less object spreads typed as the class. `instanceof Event` (and `Todo`, `Calendar`) now holds after a setter, and `Schema.encode` accepts the result. Properties the class does not declare are no longer carried through a setter: a value cast to `Event` with extra fields loses them.
- e0bb224: The parser unescapes TEXT values, so `parse(encode(calendar))` round-trips them (#23). This is a behaviour change: `SUMMARY:Lunch\, then 1:1` now parses to `"Lunch, then 1:1"`, not `"Lunch\\, then 1:1"`.
  
  - Unescaped: `SUMMARY`, `DESCRIPTION`, `LOCATION`, `COMMENT`, `CONTACT`, `NAME`, `TZNAME`, `X-WR-CALNAME` and `X-WR-CALDESC` (`\\`, `\;`, `\,`, `\n` / `\N`; other backslash sequences are kept).
  - Each `CATEGORIES` line splits at its unescaped commas: `CATEGORIES:WORK,MEETING` parses to `["WORK", "MEETING"]`, not `["WORK,MEETING"]`.
  - The encoder escapes each `CATEGORIES` item and `TZNAME`, which it wrote verbatim before.
- 7958c5a: Add `VCard`, a vCard 4.0 (RFC 6350) codec on the shared `ContentLine` layer (#26):
  
  - `parse` / `parseResult` read every card in a `.vcf` input. Groups and parameters are kept; TEXT values are unescaped; `N`, `ADR`, `ORG` and `GENDER` are structured; URIs and dates stay verbatim.
  - `encode` / `encodeResult` write one card or many.
  - `make`, `types` and `preferred` are helpers.
  - Nothing is lost: untyped properties, extra occurrences of at-most-once properties and misfit structured values are kept in `extra`.
  - Failures are `VCardParseError` (with `line` / `column`) and `VCardEncodeError`.

### Patch Changes

- 341beb9: The `effect` peer range changes form from `>=4.0.0` to `^4.0.0` per the peer-range policy. Only the form changes: the floor stays 4.0.0, tested there. Effect 5 is no longer admitted.
- 563a656: `Event`'s `priority` and `Todo`'s `priority` and `percent` fields are now `Schema.Finite` instead of `Schema.Number`, so constructing one with `NaN` or `±Infinity` throws a schema error (as any other invalid field does) instead of later encoding `PRIORITY:NaN`.
- ab848dd: Internal cleanups from the stricter lint set: `Calendar`'s pipeable setters name their parameter `current` instead of shadowing `Calendar.builder` (the emitted `.d.ts` changes only that parameter name), and the parser builds its `VCalendar` result without a type assertion. No runtime behaviour changes.
