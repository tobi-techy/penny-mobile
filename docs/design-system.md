# Penny design system

Penny should feel like texting a calm friend who already did the work. Warm off-white page, soft brown-black ink, grey bubbles, white grouped cards with big corners, Liquid Glass only on what floats. Colour appears where it means something: which agent acted, and what state a thing is in.

## Tokens (`app.forma`)

Three layers. Components read layers 2 and 3, never the palette.

| Layer | Prefix | Examples |
| --- | --- | --- |
| Palette | `palette.*` | `palette.orange.500`, `palette.gray.900` |
| Semantic colour | `surface.*` `text.*` `border.*` `status.*` `crew.*` `bubble.*` `night.*` `control.*` `brand.*` | `surface.raised`, `text.secondary`, `status.critical.tint`, `crew.errand.ink` |
| Scale | `space.*` `radius.*` `size.*` `type.*` `family.*` `duration.*` `easing.*` `shadow.*` | `space.lg`, `radius.xl`, `size.control.md`, `type.body.size` |

Naming is `group.role.variant`, lowercase, dot separated. A colour that must look the same in light and dark says `scheme=fixed`; every text colour names its background with `pair=` so `contract forma check` tests contrast.

### Colour rules

- One hue per agent: Penny orange, Mail yellow, Finance green, Errand blue, Guard pink. Each has `fill` (mark and art), `tint` (soft background) and `ink` (text on the tint).
- Status colours carry one meaning each: positive done, caution held, critical clash or block, info moved.
- `brand.<name>.tile` and `.glyph` draw the real logo of the service a task runs in.

### Type

Allo for words, Geist Mono for numbers, times, codes and tags. Every text takes one style from `design/typography.contract`:

| Style | Size / leading | Use |
| --- | --- | --- |
| `TypeDisplay` | 34 / 40 | Rare, a screen's one big line |
| `TypeTitle` | 26 / 32 | Screen and profile titles |
| `TypeHeading` | 20 / 26 | Section titles in long pages |
| `TypeHeadline` | 17 / 22 | Card titles, month name |
| `TypeBody` | 16 / 22 | Bubbles, rows |
| `TypeCallout` | 15 / 20 | Buttons, secondary rows |
| `TypeSubhead` | 14 / 19 | Item titles inside cards |
| `TypeFootnote` | 13 / 18 | Details, facts |
| `TypeCaption` | 12 / 16 | Timestamps, badges |
| `TypeLabel` | 11 / 14 mono, tracked | Tags and eyebrows, upper case |
| `TypeNumeral` | 44 / 50 | The one number on a task card |

### Glass

`buttonStyle="glass"` and `backgroundMaterial="glass"` are Liquid Glass on iOS 26 and a blur on the web. Use them for what floats over content: the chat nav, the composer, toolbars. Never on cards in the flow.

## Components

| Group | Components |
| --- | --- |
| Primitives | `Button`, `IconButton`, `Badge`, `Tag`, `Chip`, `CrewMark`, `BrandMark`, `ListRow`, `FactRow`, `SectionHeader`, `Eyebrow`, `ProgressBar`, `GroupedList`, `SettingsRow`, `ToggleRow`, `SegmentedTabs`, `ProfileHeader` |
| Chat | `ChatNav`, `MessageBubble`, `Receipt`, `DayStamp`, `AgentStatus`, `PlaceCard`, `ImagePair`, `Suggestions`, `Composer` |
| Calendar | `WeekStrip`, `MonthGrid`, `EventRow`, `DayTimeline`, `SlotPicker`, `ConflictCard` |
| Cards | `TaskCard`, `DailyBrief`, `StepTrail` |

## Writing in components

- Lead with a sentence, then the number, then the proof.
- Buttons name the outcome: "Send and move call", "Book with Face ID".
- Every card ends in one next step.
- Plain words. No payment-rail jargon in anything a person reads.
