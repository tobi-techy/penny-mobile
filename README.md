# Penny

Penny runs the everyday: mail, plans, errands, bills and reminders, handled by a small crew of agents you talk to in one thread. Built with [Exact](https://exact.expo.dev) for iPhone, with the web as a preview host.

## Run it

Install Exact from source ([guide](https://exact.expo.dev/docs/start.md)), then from this folder:

```sh
exact check          # types, tokens and styles
exact check ios      # what iOS will draw
exact dev            # live reload; press i for the iOS Simulator, w for the web
```

The app opens on the chat. Tap Penny in the top bar to open the design system gallery at `/design`.

## Layout

| Path | What lives there |
| --- | --- |
| `app.json` | App identity |
| `app.forma` | Every design token: palette, semantic colours, crew, space, radius, size, type scale, motion, elevation, icons |
| `app.contract` | Root component and routes |
| `design/typography.contract` | Allo and Geist Mono, and the type ramp (`TypeDisplay` … `TypeLabel`) |
| `components/` | Primitives, plus `chat/`, `calendar/` and `cards/` |
| `gallery/` | The chat screen and the `/design` gallery pages, with sample data in `gallery/data/` |
| `assets/` | Fonts, template icons (crew mascots, brand logos) and card art |
| `docs/design-system.md` | How the tokens are named and how to use them |

Fonts: Allo by Josh Puckett (SIL OFL, `assets/fonts/Allo-OFL.txt`) and Geist Mono (SIL OFL). Brand logos are from Simple Icons and remain their owners' trademarks.
