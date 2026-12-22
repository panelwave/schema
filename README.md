# PanelWave JSON Schema

**Official JSON Schema definitions for the PanelWave dynamic graphic novel format.**

[![Schema Version](https://img.shields.io/badge/schema-1.24.0-blue.svg)](./1.0/panelwave.schema.json)
[![JSON Schema](https://img.shields.io/badge/json--schema-2020--12-green.svg)](https://json-schema.org/draft/2020-12/schema)
[![License](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey.svg)](LICENSE)

> **Documentation:** [docs.panelwave.org/schema/overview](https://docs.panelwave.org/schema/overview)

## Overview

PanelWave is an open JSON format for creating dynamic, interactive graphic novels that combine panels, layers, motion, sound, and branching narratives. This repository contains the official JSON Schema definitions that validate PanelWave manifest files.

### What is PanelWave?

PanelWave enables creators to build modern graphic novels with:

- **Graph-based storytelling** - Panels as nodes, transitions as edges with conditions
- **Layered panels** - Images, audio, video, speech bubbles, and hotspots
- **Multilingual support** - Localized assets, text, and fallback logic
- **Multiple output formats** - Mobile portrait, big-screen landscape, A4/US print, 16:9 video
- **Interactive features** - Decision trees, variables, conditional content
- **Accessibility first** - ARIA labels, keyboard navigation, captions, transcripts
- **Monetization ready** - Flexible paywalls, entitlements, and age gates

## Schema Files

### Current Version: 1.24.0

- **Location**: [`1.0/panelwave.schema.json`](./1.0/panelwave.schema.json) (minor versions are additive and ship in-place within the `1.0/` major-version folder; see [Schema Evolution](#schema-evolution))
- **Schema ID**: `https://panelwave.org/schema/1.0/panelwave.schema.json`
- **Draft**: JSON Schema 2020-12

## Quick Start

### Basic Manifest Structure

A PanelWave manifest requires three top-level sections:

```json
{
  "panelwave": {
    "version": "1.24.0",
    "schema": "https://panelwave.org/schema/1.0/panelwave.schema.json"
  },
  "meta": {
    "id": "my-comic",
    "title": { "en-US": "My Comic" },
    "locales": ["en-US"],
    "default_locale": "en-US"
  },
  "chapters": [
    {
      "id": "ch-01",
      "panels": {
        "panel-01": {
          "layers": [
            {
              "id": "bg",
              "assetId": "img-background"
            }
          ]
        }
      },
      "graph": {
        "entry": "panel-01",
        "edges": []
      }
    }
  ]
}
```

### Validating Your Manifest

#### Using Node.js with AJV

```bash
npm install ajv ajv-formats
```

```javascript
const Ajv = require('ajv');
const addFormats = require('ajv-formats');
const schema = require('./schema/1.0/panelwave.schema.json');
const manifest = require('./my-comic/panelwave.json');

const ajv = new Ajv({ strict: false, allErrors: true });
addFormats(ajv);
const validate = ajv.compile(schema);

if (validate(manifest)) {
  console.log('✓ Manifest is valid');
} else {
  console.error('✗ Validation errors:', validate.errors);
}
```

#### Using the PanelWave CLI (Recommended)

```bash
# Install CLI
npm install -g @panelwave/cli

# Validate a manifest
panelwave validate ./my-comic/panelwave.json

# Validate against a specific schema version
panelwave validate ./my-comic/panelwave.json --schema 1.0.0
```

## Schema Structure

### Top-Level Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `panelwave` | Object | ✓ | Format version and schema reference |
| `meta` | Object | ✓ | Work metadata (title, creators, locales) |
| `chapters` | Array | ✓ | Chapter definitions with panels and flow graph |
| `assets` | Object |  | Asset catalog with images, audio, video |
| `variables` | Object |  | Variable definitions for conditional logic |
| `settings` | Object |  | Global UI/UX defaults and preload settings |
| `localization` | Object |  | Translation workflow state: locales, entries, glossary (since 1.5; rendering consumers may ignore it) |
| `extras` | Object |  | Additional content (covers, character sheets, bonus art) |
| `paywall` | Object |  | Entitlement and paywall rules |
| `tracking` | Object |  | Analytics and event tracking configuration |
| `ui` | Object |  | Branding and UI customization |
| `distribution` | Object |  | Where the work lives and how channels may present it: canonical address, the author's terms, checkout, editions (since 1.15) |
| `sources` | Array |  | The work's source list, cited from panel footnotes (since 1.17) |
| `closing` | Object |  | A page from the creator after the last panel: thank-you, support call, share, newsletter, feedback, links (since 1.24) |

### Key Definitions

#### Output Formats

PanelWave supports multiple output targets:

- `flex-landscape` - Responsive landscape (default web)
- `mobile-portrait` - Mobile/phone portrait
- `bigscreen-landscape` - Desktop/TV landscape
- `a4-portrait` / `a4-landscape` - A4 print formats
- `us-portrait` / `us-landscape` - US Letter print formats
- `video-16-9` - Video export (1080p/4K)

#### Localization

All user-facing strings support the `LocalizedString` pattern:

```json
{
  "title": {
    "en-US": "Night Shift",
    "de-DE": "Nachtschicht",
    "fr-FR": "Équipe de nuit"
  }
}
```

Locales follow BCP-47 format (`en-US`, `de-DE`, `ja-JP`, etc.).

Artwork can be localized too. Since 1.11.0 an image variant may carry a `locale`: an image with a sign, a title card or lettering drawn into it lists one variant (or one width ladder) per language next to the language-neutral ones. Players narrow the variants to the reader's language first — exact locale, then the same base language, then the variants without `locale`, then `meta.default_locale` — and choose by width or density among those:

```json
{
  "id": "img-floor-hello",
  "category": "image",
  "variants": [
    { "src": "floor-hello.png", "w": 2048, "h": 1152 },
    { "src": "floor-hallo.png", "w": 2048, "h": 1152, "locale": "de-DE" },
    { "src": "floor-bonjour.png", "w": 2048, "h": 1152, "locale": "fr-FR" }
  ]
}
```

Audio and video variants have carried `locale` since 1.0 (voice-over, dubbed clips; see [Spoken Lines](#spoken-lines-voices)); `file` variants since 1.10.0.

#### Graph-Based Flow

Chapters use a graph structure where panels are nodes:

```json
{
  "graph": {
    "entry": "panel-01",
    "edges": [
      {
        "from": "panel-01",
        "to": "panel-02",
        "transition": {
          "type": "slide",
          "dir": "left",
          "durationMs": 500
        }
      },
      {
        "from": "panel-02",
        "to": "panel-03-left",
        "condition": { "==": [{ "var": "choice" }, "left"] }
      },
      {
        "from": "panel-02",
        "to": "panel-03-right",
        "condition": { "==": [{ "var": "choice" }, "right"] }
      }
    ]
  }
}
```

`entry` and every edge's `from` are panels of the chapter that holds the graph. An edge's `to` (like a hotspot's `goTo`) may name a panel of **another chapter** of the work — a chapter transition, or a jump from the last chapter into an endings chapter; the reader then continues in that chapter. A panel without outgoing edges ends its chapter, and reading continues with the next chapter's `entry`.

#### Variables and Conditions

Define variables with scope and persistence:

```json
{
  "variables": {
    "definitions": [
      {
        "id": "user.age",
        "type": "integer",
        "scope": "global",
        "default": 18,
        "readOnly": true
      },
      {
        "id": "prefs.speech",
        "type": "boolean",
        "scope": "persistent",
        "default": true
      },
      {
        "id": "chapter.choice",
        "type": "enum",
        "enum": ["door-left", "door-right", "none"],
        "scope": "chapter",
        "default": "none"
      }
    ]
  }
}
```

Conditions use [JSON Logic](https://jsonlogic.com/) syntax:

```json
{
  "condition": {
    "and": [
      { ">=": [{ "var": "user.age" }, 16] },
      { "==": [{ "var": "prefs.explicit" }, true] }
    ]
  }
}
```

#### Panel Structure

Panels support layers, speech bubbles, hotspots, and media:

```json
{
  "panels": {
    "panel-01": {
      "title": { "en-US": "The Alley" },
      "layers": [
        {
          "id": "background",
          "assetId": "img-alley",
          "z": 0
        },
        {
          "id": "character",
          "assetId": "img-detective",
          "z": 10,
          "parallaxDepth": 0.3
        }
      ],
      "speechBubbles": [
        {
          "id": "sb-1",
          "characterId": "detective-mira",
          "text": { "en-US": "Something's not right here." },
          "shape": { "type": "ellipse", "x": 0.6, "y": 0.2, "w": 0.25, "h": 0.15 }
        }
      ],
      "hotspots": [
        {
          "id": "door-left",
          "shape": { "type": "rect", "x": 0.1, "y": 0.4, "w": 0.15, "h": 0.3 },
          "label": { "en-US": "Left door" },
          "action": {
            "type": "goTo",
            "to": "panel-02",
            "mutations": [
              { "op": "set", "var": "chapter.choice", "value": "door-left" }
            ]
          }
        }
      ],
      "audio": [
        {
          "assetId": "sfx-rain",
          "role": "ambient",
          "loop": true,
          "volume": 0.3
        }
      ]
    }
  }
}
```

#### Bold and Italic in Balloon Text

Balloon text (`SpeechBubble.text`) is plain text, lettered as typed and never parsed as HTML. Since 1.21.0 two marks emphasize words:

| Mark | Lettered |
|---|---|
| `**word**` | in the **bold** cut of the balloon font |
| `*word*` | in its *italic* cut — no change when the balloon font is italic already |
| `***word***` | bold and italic |
| `\*` | a literal asterisk (`\\` a literal backslash) |

- An opening mark is followed by a non-space, a closing mark is preceded by one. A mark without a partner letters as an asterisk.
- Asterisks inside a word (`f*ck`, `5*3`) or between two symbols (`#@*!`) are never marks, so censoring and grawlixes letter as typed. A pair therefore sits at word edges: `**Wow**!` and `(*sigh*)` work, emphasis inside a word does not.
- Marks nest (`**very *very* important**`) and may span manual line breaks. Nothing else is markup: no underscores, no HTML.
- Every language carries its own marks (the stressed word differs between languages).

Players pick the faces from the balloon's `fontFamily`: a family with its own bold or italic cut uses it (PanelWave's built-in Ames Pro letters bold in *Ames Bold Italic*), any other family gets `font-weight: bold` / `font-style: italic`. A family whose name contains *Italic* or *Oblique* is not slanted further; one whose name contains *Bold*, *Black* or *Heavy* is not emboldened further. Players load those faces before they measure the balloon, so a balloon grows for its wider bold letters.

Voices and other plain-text uses (speech synthesis, scripts, search) read the words without the marks.

```json
"speechBubbles": [
  { "id": "sb-1", "characterId": "mira", "text": { "en-US": "Still living on **air** and *ink*?", "de-DE": "Lebst du noch von **Luft** und *Tusche*?" }, "shape": { "x": 0.1, "y": 0.08, "w": 0.34, "h": 0.2 } }
]
```

Players before 1.21 letter the marks as asterisks. A complete example is sample 26 (`balloon_emphasis`).

#### Timed Speech Balloons

Since 1.10.0 a speech bubble can wait for its line: **`showAtMs`** is the time in milliseconds on the panel's clock when the balloon appears (0, the default, means with the panel). On a panel with an `on-view` video layer the clock starts when the video starts playing and pauses while it is paused or buffering, so a two-person dialogue follows the clip; otherwise it starts when the panel is shown, like a panel animation. A balloon with a later time is hidden until then and fades in; once shown it stays, and entering the panel again restarts the clock. Reduced-motion and print renders show every balloon at once.

```json
"speechBubbles": [
  { "id": "sb-right", "characterId": "mira", "text": { "en-US": "You came back." }, "shape": { "x": 0.58, "y": 0.08, "w": 0.32, "h": 0.18 } },
  { "id": "sb-left", "characterId": "jonas", "text": { "en-US": "I never left." }, "shape": { "x": 0.08, "y": 0.12, "w": 0.3, "h": 0.16 }, "showAtMs": 2400 }
]
```

#### Spoken Lines (Voices)

A speech bubble can carry its spoken line: `audioAssetId` names an audio asset of the catalog (`role: "voiceover"`). A line recorded or generated per language lists one `AudioVariant` per locale on that one asset; players narrow the variants to the reader's language the way they narrow image variants (exact locale, then the same base language, then the variants without `locale`, then `meta.default_locale`) and pick a playable one. Since 1.12.0 players play the line when the balloon appears (`showAtMs` on the panel clock), one bubble after another in array order, while the reader's **Voices** toggle is on; its initial state is `settings.ui.voicesDefault` (off by default — a work with spoken lines sets it on) and `settings.ui.controls.showVoicesToggle` hides the control. Readers who prefer listening can turn the balloons off (the Speech toggle) and keep the voices.

```json
"assets": {
  "catalog": [
    {
      "id": "voice-sb-right",
      "category": "audio",
      "role": "voiceover",
      "durationMs": 1800,
      "variants": [
        { "src": "audio/sb-right.en-US.mp3", "locale": "en-US" },
        { "src": "audio/sb-right.de-DE.mp3", "locale": "de-DE" }
      ]
    }
  ]
},
"speechBubbles": [
  { "id": "sb-right", "characterId": "mira", "text": { "en-US": "You came back.", "de-DE": "Du bist zurück." }, "shape": { "x": 0.58, "y": 0.08, "w": 0.32, "h": 0.18 }, "audioAssetId": "voice-sb-right" }
]
```

#### Content Widget Layers

Since 1.10.0 a panel can carry **content widgets** next to its artwork: reader-facing UI that the player draws with the work's theme (`ui.theme`), placed like any layer by `x`/`y`/`width`/`height` in the layer reference space (`width` and `height` are required for widgets). All five share `title` (LocalizedString), `appearance` (`card` | `plain`) and optional `themeOverrides` (`ThemeColors`); `visibleIf` applies.

| `kind` | Shows | Key fields |
|---|---|---|
| `download` | A file card: type icon, name, size | `assetId` → catalog item of category `file`; `fileName` (LocalizedString, default = the variant's `fileName`), `description`, `showIcon`, `showSize` |
| `audioPlayer` | Play/pause, waveform, position, click/drag to seek | `assetId` → `audio` item (its `waveform` and `durationMs`); `showWaveform`, `showTime`, `duckMusic`, `startAtMs`, `keepPlaying` (keep playing when the reader moves on; default: stops on leaving the panel). Never autoplays — panel background audio stays `kind: "audio"` |
| `videoPlayer` | Poster or button that opens the video in a modal with play/pause, position and seeking | `assetId` → `video` item (its `poster`); `trigger` (`poster` \| `button`), `autoplayInModal`, `showDuration` |
| `scrollText` | Longer text scrolling inside its box, or a page of text (`layout: "reading"`, 1.16) | `text` (LocalizedString), `format` (`plain` \| `markdown` — a safe subset, no raw HTML; `---` = column break / divider), `layout` (`box` \| `reading`), `styleRef` / `style` |
| `iframe` | An embedded external page | `src` (**https only**), `title` (required), `allow` (fullscreen, autoplay, encrypted-media, picture-in-picture, clipboard-write), `sandbox` (`default` \| `strict` \| `none`), `lazy`, `showOpenLink` |

```json
{
  "kind": "download",
  "id": "ly-worksheet",
  "z": 11,
  "x": 60, "y": 620, "width": 420, "height": 96,
  "assetId": "file-worksheet",
  "fileName": { "en-US": "Worksheet 3.pdf", "de-DE": "Arbeitsblatt 3.pdf" }
}
```

The work-wide look lives in `ui.theme`: `mode` (`light` | `dark` | `auto`), `colors` (surface, onSurface, surfaceMuted, onSurfaceMuted, accent, onAccent, border, focus, track, progress, waveform, waveformProgress, link, backdrop), `fonts.ui` / `fonts.body` (`family` + `fallback`), `shape` (`radius`, `borderWidth`, `shadow`) and `density`. Missing colours derive from `ui.branding`, then from the player's defaults for `mode`. A complete example is sample 16 (`content_widgets`).

#### Sound Effects

Since 1.18.0 a panel can carry **sound effects**: a word as display lettering — BOOM, KRAK, ドドド — with an optional sound. A sound effect is a layer of `kind: "sfx"`, so it sits among the artwork layers (behind a figure, in front of everything), can be animated by keyframes and hidden by `visibleIf`.

```json
{
  "kind": "sfx",
  "id": "sfx-door",
  "z": 3,
  "text": { "en-US": "SLAM!", "de-DE": "RUMMS!" },
  "styleRef": "impact",
  "style": { "fill": "#E8392B" },
  "x": 980, "y": 90, "width": 700, "height": 260, "rotation": -12,
  "showAtMs": 400,
  "assetId": "aud-door-slam", "gain": 0.9, "soundOffsetMs": -60
}
```

- **The box is the size.** The lettering is fitted to the layer box (`x`, `y`, `width`, `height` in the layer reference space, `rotation` about its centre); there is no font size. `fit: "contain"` (default) scales it evenly and centres it, `"stretch"` fills the box in both directions. A longer word in another language is fitted to the same box. Consumers never clip the lettering to the box.
- **Text** is a `LocalizedString`. A language without an entry shows the work's default language — a sound effect is not a missing translation. Line breaks are explicit (`\n`).
- **Sound** is optional: `assetId` names an audio item of the catalog, played once on the sound-effects bus at `showAtMs + soundOffsetMs` (never before 0; a negative offset lets the sound lead). `showAtMs` follows the rules of `SpeechBubble.showAtMs`. A layer hidden by `visibleIf` plays nothing. Sounds without lettering stay in `Panel.audio`.
- **Readers' toggles:** the speech toggle does not hide sound effects; the sound-effects toggle silences the sound and leaves the lettering. Print and other static output show every sound effect at once, without entrance and without sound.

**The SFX style sheet** keeps a work's sound effects consistent. `settings.typography.sfx_style` is the base style all of them share; `settings.typography.sfxStyles` holds named styles, each a diff over the base. A name says what kind of sound it is — the built-in names are `impact`, `sharp`, `whoosh`, `rumble`, `soft`, `voice`, `electric`, `eerie`; a work may add its own. Cascade: format default → `sfx_style` → `sfxStyles[styleRef]` → the layer's `style`.

```json
"typography": {
  "sfx_style": { "fontFamily": "'Bangers', 'Comic Neue', sans-serif", "strokeColor": "#111111", "strokeWidth": 0.07 },
  "sfxStyles": {
    "impact": { "fill": "#FFD400", "fill2": "#FF7A00", "outerStrokeColor": "#FFFFFF", "outerStrokeWidth": 0.05, "shadowStyle": "block", "shadowColor": "#111111" },
    "whoosh": { "fill": "#FFFFFF", "slant": 14, "grow": 0.35 }
  }
}
```

All lengths of a style (`SfxStyle`) are in **em** — 1 = the letter size the box fit produces:

| Group | Fields |
|---|---|
| Face | `fontFamily` (default `'Bangers', 'Comic Neue', sans-serif`), `uppercase` (default `true`), `letterSpacing`, `lineHeight`, `writingMode` (`horizontal` \| `vertical`) |
| Fill | `fill` (default `#FFD400`), `fill2` (second colour → one gradient across the word), `fillAngle` (90 = top to bottom) |
| Outline | `strokeColor` (default `#000000`), `strokeWidth` (default 0.08) — drawn behind the fill; `outerStrokeColor`, `outerStrokeWidth` (a second outline around the first); `lineJoin` |
| Shadow | `shadowColor` (absent = none), `shadowX`, `shadowY`, `shadowBlur`, `shadowStyle` (`drop` \| `block` — the solid 3-D block) |
| Shape | `arc` (bend), `wave`, `grow` (letters grow or shrink along the word), `slant` (shear), `jitter` (letters turned and shifted, seeded by the layer id) |
| Entrance | `enter` (`none` \| `pop` \| `slam` \| `shake` \| `fade` \| `wipe`), `enterMs` |

Letters are laid out one by one, which is what makes `arc`, `wave`, `grow` and `jitter` possible. Scripts whose letters join or reorder (Arabic, Devanagari and others) are drawn as one run; those four fields are ignored for them.

**Where a sound comes from:** any catalog item may carry `attribution` (`title`, `author`, `source`, `license`, `licenseUrl`, `changes`, `required`). When `required` is `true` (for example a CC BY sound), a consumer that plays or distributes the asset must make the credit reachable for its audience.

**Whose voice it is:** since 1.19.0, `meta.voice_credits` lists the voices from a voice library that the work's audio uses, once per voice: `name` (required), `owner` (who shared it, as the library names them), `url` (the owner's public page), `library` (e.g. "ElevenLabs Voice Library") and `locales` (the languages whose audio uses it; absent = all). Players list them with the sound credits.

```json
"voice_credits": [
  { "name": "Anna", "owner": "@example (YouTube)", "url": "https://www.youtube.com/@example", "library": "ElevenLabs Voice Library", "locales": ["de-DE"] }
]
```

#### Text Panels and Text Blocks

Since 1.22.0 a panel can be made of type: a chapter heading, a part divider, a quote, an intertitle (*Three years later*), a dedication, *The End*. The words are a layer of `kind: "displayText"` — a **text block** — and stay text all the way to the reader: set again for every box and every language, translated like the rest of the work, read by screen readers as a heading or a quotation.

```json
{
  "kind": "displayText",
  "id": "text-ch3",
  "z": 0,
  "purpose": "chapter",
  "styleRef": "chapter",
  "texts": {
    "kicker":   { "en-US": "Chapter {chapter.number}", "de-DE": "Kapitel {chapter.number}" },
    "title":    { "en-US": "{chapter.title}" },
    "subtitle": { "en-US": "Munich, winter 1987", "de-DE": "München, Winter 1987" }
  },
  "style": { "accent": "#C8102E" },
  "stripHeight": 1.2,
  "audioAssetId": "voice-text-ch3"
}
```

- **Text by role.** `texts` holds up to six roles, each a `LocalizedString`: `kicker` (the small line above), `title`, `subtitle`, `body` (the quote, the dedication), `attribution` (who said it) and `number` (a numeral as a graphic element). A design decides which roles it shows, where and how. Every role accepts the marks of balloon text (`**bold**`, `*italic*`). A role with no text in the language shown falls back along the locale chain; a role still empty is left out.
- **The box is the size.** There is no font size. The consumer finds the largest type for which the stack of roles fits the box, breaks the lines for that box and that language (headings in even lines, running text without a lone last word) and never clips.
- **A text panel** is a panel without an image or video layer whose text block has no box (`x`, `y`, `width`, `height` absent). It has no aspect of its own: panel view gives it the viewport, page view and print the placement's frame, vertical scroll view the strip width × `stripHeight`, canvas view the placement's world rectangle. The text block is set for exactly that box and paints its ground over all of it; the panel's other layers use a reference space 1024 units tall and as wide as that box's aspect. A text block **with** a box — a title lettered over a splash image — is set once for its box and scales with the panel.
- **`purpose`** says what the block is: `chapter`, `part`, `quote`, `intertitle`, `dedication`, `end`, `credits`, `note`. It drives the accessible markup (a heading, a quotation with its source, paragraphs). A text panel of purpose `chapter` that starts its chapter is the chapter's heading: a consumer that draws chapter dividers of its own (as a scroll view does) leaves its divider out there.
- **Placeholders**, resolved by the consumer per language before layout: `{chapter.number}` (the chapter's position among the numbered chapters, from 1), `{chapter.number:roman}` (III), `{chapter.number:00}` (03), `{chapter.title}`, `{work.title}`. `\{` is a literal brace; an unknown placeholder is shown as typed. **`Chapter.numbered: false`** leaves a prologue or an interlude out of the count; there a role that names a `{chapter.number…}` placeholder is left out whole (*Chapter {chapter.number}* does not leave *Chapter* behind).
- **Voice.** `audioAssetId` is the block read aloud, one audio variant per language. With the reader's Voices toggle on it plays as the first voice line of its panel; on a text panel without a spoken description it is also what the Describe-panels toggle plays, never twice for one visit.
- **Motion and print.** A design may let the text appear quietly (`enter`: `fade`, `rise`, `lines`). Not for readers who prefer reduced motion, never in print or other static output.

**The text panel sheet** keeps a work's text blocks consistent. `settings.typography.display_style` is the base all of them share — usually two typefaces and three colours; `settings.typography.displayStyles` holds named designs, each a diff over the base. The built-in names are the eight purposes; a work may add its own. Cascade: format default → `display_style` → `displayStyles[styleRef]` → the layer's `style`; `roles` merge per role.

```json
"typography": {
  "display_style": {
    "headingFont": "'Anton', 'Arial Narrow', sans-serif",
    "textFont": "'Crimson Text', Georgia, serif",
    "ink": "#111111", "ground": "#F6F1E7", "accent": "#C8102E"
  },
  "displayStyles": {
    "chapter": { "align": "start", "valign": "bottom", "rule": "title", "roles": { "title": { "case": "upper", "wrap": "fit" } } },
    "quote": { "quoteMarks": "big", "roles": { "body": { "size": 1 }, "attribution": { "size": 0.5 } } },
    "intertitle": { "ground": "#111111", "ink": "#F6F1E7", "roles": { "title": { "size": 0.6 } } }
  }
}
```

The **unit** is the font size of a role with `size` 1; lengths in **em** are multiples of it, shares are of the box's short side.

| Group | Fields of `DisplayStyle` |
|---|---|
| Faces and colours | `headingFont` (default `'Anton', 'Arial Narrow', sans-serif`), `textFont` (default `'Crimson Text', Georgia, serif`), `ink` (`#111111`), `ground` (`#FFFFFF`), `accent` (`#C8102E`) |
| Ground | `ground2` + `groundAngle` (gradient), `groundAssetId` (an image, cover-fitted), `groundFocusX`, `groundFocusY`, `groundDim` (ground colour over the image), `groundOpacity` (0 = none) |
| Layout | `align` (`start` \| `center` \| `end`), `valign` (`top` \| `middle` \| `bottom`), `padding` (share), `gap` (em), `order` (roles top to bottom), `maxUnit` (largest unit, share) |
| Ornaments | `rule` (a line after a role) + `ruleWidth`, `ruleWeight`; `frameWeight`, `frameInset`; `quoteMarks` (`none` \| `inline` \| `hang` \| `big`, in the marks of the language); `numberPlace` (`flow` \| `behind`) + `numberOpacity` |
| Entrance | `enter` (`none` \| `fade` \| `rise` \| `lines`), `enterMs` |
| Roles | `roles.<role>` (`DisplayRoleStyle`): `font` (`heading` \| `text` \| a family list), `size` (× unit), `case`, `letterSpacing`, `lineHeight`, `color` (`ink` \| `accent` \| `ground` \| a colour), `opacity`, `wrap` (`balance` \| `pretty` \| `fit`), `measure`, `maxLines`, `align`, `strokeColor`, `strokeWidth`, `shadowColor`, `shadowX`, `shadowY`, `shadowBlur` |

A text block **with a box** (`x`, `y`, `width`, `height`: words on artwork) has no ground unless the base style, the design or its own `style` names `groundOpacity`, and its box is the size limit: the design's `maxUnit` does not apply there, only the block's own.

Players before 1.22 skip `displayText` layers (the rule for unknown layer kinds): a text panel is an empty panel there. A complete example is sample 27 (`text_panels`).

#### Reading Arrows

Some page layouts do not tell the reader where to go next: two stacked panels beside a tall one, staggered or overlapping panels. Since 1.23.0 a page can carry arrows that lead from a panel to the next one:

```json
{
  "settings": {
    "typography": {
      "reading_arrow_style": { "shape": "arrow", "line": "hand-drawn", "size": 3.5, "color": "#ffffff", "outlineColor": "#000000", "outlineWidth": 2 }
    }
  },
  "chapters": [{
    "pages": [{
      "id": "ch1-pg-A4",
      "layout": { "format": "a4-portrait", "placements": [] },
      "readingOrder": ["p1", "p2", "p3", "p4"],
      "readingArrows": [
        { "from": "p1" },
        { "from": "p2", "offset": [0.02, -0.01], "angle": -45, "scale": 1.25 }
      ]
    }]
  }]
}
```

- **The target is not stored.** An arrow leads to the panel that follows `from` in the page's `readingOrder` (the placements' order when the page has none). It can never contradict the order, and it follows when the order changes. An entry whose panel is not placed on the page, or that has no following panel, is ignored; of two entries with the same `from` the first counts.
- **The place is computed** from the two frames: in the gap between panels that stand side by side or one above the other, on the line between their centres otherwise, and always inside the bounding box of the page's frames. `offset` moves the arrow from there (fractions of the page size), `angle` turns it (degrees clockwise from "to the right"), `scale` resizes it.
- **One look per work**, `settings.typography.reading_arrow_style`: `shape` (`arrow`, `chevron`, `triangle`), `line` (`clean`, `hand-drawn`), `size` (percent of the page's shorter side), `color`, `outlineColor`, `outlineWidth` (px of the page's format frame).
- **Only where a whole page is shown:** page view and print. Not in panel view, vertical scroll view or canvas view.
- **On a branching page** an arrow never shows a path the reader has not chosen: it skips the panels the reader decided against, and it is not drawn while the next panel is still hidden behind an open choice.

Players before 1.23 ignore reading arrows. A complete example is sample 28 (`reading_arrows`).

#### Footnotes and Sources

Since 1.17.0 a panel can carry **footnotes**: notes and source references that readers open with a click or tap on a small numbered mark. `Panel.footnotes` (at most 20) holds them in order; each has an `id` (unique in the panel) and one of three shapes:

| Shape | Fields | Readers see |
|---|---|---|
| Note | `text`, optional `url` | The text and the link |
| Free-text source | `kind: "source"`, `text`, optional `url` | The text (it is the citation) and the link |
| Listed source | `sourceId`, optional `locator`, `text`, `url` | The cited source's `citation` followed by the `locator` ("p. 45"), then `text` as a remark; the footnote's `url`, else the source's |

`text`, `locator` and `Source.citation` are LocalizedStrings; `text` and `citation` use the Markdown subset of scroll text (bold, italic, lists, `http(s)` / `mailto` links, no raw HTML). Links (`url`) are `http` or `https` only.

**Where the mark sits:** on the speech bubble `bubbleId` while that bubble is shown (it follows the bubble's position, growth per language and `showAtMs`); else at `anchor` (`[x, y]`, 0–1 in the panel box, like hotspot shapes); else in the panel's bottom-right corner (bottom-left in right-to-left works).

**Numbers** are derived, never stored, and run through the chapter starting at 1, in the reading order of the page format being shown or printed: the chapter's pages of that format in order, on each page the panels in `readingOrder`, then the panels on no page of that format in `chapter.panels` order. A panel counts once; its footnotes count in array order. Language, reading path and variants never change a number. Two formats that order panels differently can number the same footnote differently. A panel whose content was withheld (paywall, `x-locked`) may carry `x-footnote-count` instead of its footnotes, so the numbers after it stay put.

**The source list** — top-level `sources` — holds each source once: `id`, `citation` (per language), optional `name` (a short form such as "Author 2024", used in pickers and in printed notes, which then print the full citation once in the source list) and optional `url`, in bibliography order.

Variants do not replace footnotes (`PanelPartial` has no `footnotes`). `settings.ui.footnotesDefault` (default `true`) is the initial state of the reader's footnote toggle, which hides or shows the marks; `ui.controls.showFootnotesToggle` hides the control. Opening a footnote reports `footnoteOpen` when tracking allows it.

```json
"sources": [
  { "id": "src-hopkins", "name": "Hopkins 2019",
    "citation": { "en-US": "J. Hopkins: *The Night Shift*. Harbour Press, 2019." },
    "url": "https://example.org/night-shift" }
],
"chapters": [{
  "panels": {
    "panel-01": {
      "speechBubbles": [{ "id": "sb-1", "text": { "en-US": "Forty beds, one nurse." }, "shape": { "x": 0.1, "y": 0.08, "w": 0.4, "h": 0.16 } }],
      "footnotes": [
        { "id": "fn-1", "sourceId": "src-hopkins", "locator": { "en-US": "p. 45", "de-DE": "S. 45" }, "bubbleId": "sb-1" },
        { "id": "fn-2", "anchor": [0.72, 0.31], "text": { "en-US": "The poster is the one from chapter 1.", "de-DE": "Das Plakat ist das aus Kapitel 1." } },
        { "id": "fn-3", "kind": "source", "text": { "en-US": "Interview with a ward nurse, March 2025." } }
      ]
    }
  }
}]
```

A complete example is sample 21 (`panel_footnotes`).

#### Panel Descriptions

Since 1.19.0 a panel's description can be heard. `Panel.accessibility.alt` (a LocalizedString, in the format since 1.0) says what a sighted reader sees first, in one to three sentences, without the balloon text — balloons are read on their own. Players use it as the panel's accessible name (`aria-label` / image `alt`), falling back to the alt text of the panel's main image.

`accessibility.audioAssetId` names an audio catalog item of role `description` that reads `alt` aloud, usually with one source per locale. With the reader's **Describe panels** toggle on:

- entering a panel plays its description first; the panel's clock — balloon `showAtMs`, voices, sound effects, the autoplay duration — starts when it ends;
- other audio (music, ambience) keeps playing, lowered under the description;
- leaving the panel stops it; in page and canvas views the current panel's description plays when the panel becomes current.

The toggle is independent of Voices: descriptions can play with voices off. `settings.ui.descriptionsDefault` (default `false`) is its initial state, an audio-described edition sets it to `true`; `ui.controls.showDescriptionsToggle` (default `false`) shows it, and a manifest sets it when panels have spoken descriptions.

```json
"p-street": {
  "accessibility": {
    "alt": { "en-US": "A rainy street at night. Mo stands under a broken lamp, holding a letter." },
    "audioAssetId": "voice-panel:p-street"
  }
}
```

A complete example is sample 24 (`panel_descriptions`).

#### Vertical Scroll View

Since 1.20.0 a work can offer **vertical scroll view** on phones and tablets: the panels on the reader's path, full width, one below the other, read by scrolling. It is switched on per output format in `settings.outputPresets`, like `canvasView`:

- **`FormatPreset.scrollView`** (default `false`) offers it on screens whose **home format** is that format: `mobile-portrait` on phones, `tablet-portrait` on tablets. The home format follows the device, not its orientation, and not the page sequence that page view shows. Other formats ignore the flag in 1.20.
- **`FormatPreset.scrollGap`** (0–0.5, default `0.05`) is the gap between panels as a share of the strip width; **`PanelFormatView.scrollGapBefore`** (0–2) overrides it above one panel, for pacing. Players read the home format's entry, else `mobile-portrait`'s.
- **`FormatPreset.startView`** (`ask` | `page` | `scroll`, default `ask`) is the view a new reader starts in. `ask` lets the player ask. A reader's own remembered choice, and a host or link that names a view, win over it.

Player rules:

- **Strip:** one column, the screen width up to 800 CSS px, centred beyond that.
- **Size:** a panel fills the strip width. A panel with a `minimalFocusRect` for the home format (else for `mobile-portrait`) is enlarged until that rect fills the width — at most 3× — and cut at the sides only, never at the top or bottom. Balloons and footnote marks are kept inside the visible part, as in a framed page placement (1.13). Without a rect the whole panel is shown.
- **Order:** the reader's path through the graph, across chapters. A decision ends the strip with a choice; the chosen branch follows below it. A locked or age-gated panel ends the strip with the lock or the age question.
- **Left out:** edge and page transitions (scrolling is the transition). Animations, timed balloons and panel sound start when a panel becomes the current one.
- **Events:** `view_change` (`{ from, to, source }`) when the reader switches views.

```json
"settings": {
  "outputPresets": {
    "mobile-portrait": { "scrollView": true, "scrollGap": 0.05, "startView": "ask" },
    "tablet-portrait": { "scrollView": true }
  }
}
```

`settings.ui.scrollingDefault` is an older field without defined meaning and is unrelated to scroll view.

A complete example is sample 25 (`scroll_view`).

#### Balloon Size (Low Vision)

Since 1.20.0 readers on tablets and larger can make the speech balloons bigger in **panel view**: *Large* keeps lettering at least 18 CSS px on screen, *Extra large* at least 26 px. A balloon below the minimum grows (body and tail) about its tail tip, stays inside the visible panel and re-wraps when it gets too wide; balloons already big enough stay. Phones (short side under 600 CSS px), page, scroll and canvas view and print keep normal balloons. The reader's choice is stored with the player's preferences and keeps applying on every panel and visit.

- **`settings.ui.balloonSizeDefault`** (`normal` | `large` | `extra-large`, default `normal`): the size a reader starts with who has not picked one.
- **`settings.ui.showBalloonSizeToggle`** (default `true`): `false` hides the switch; the work's default then applies and a reader's stored choice is not used in this work.

```json
"settings": { "ui": { "balloonSizeDefault": "large", "showBalloonSizeToggle": true } }
```

#### Panel Animations

`Panel.animations` animates a panel while it is shown: a camera move between two viewport rects, layer keyframes, or both, on one timeline (`durationMs`, optional `loop`). Keyframes with the same `layerId` and `property` form a track; values are interpolated between neighbouring keyframes with the easing of the earlier one, and hold before the first and after the last keyframe.

```json
{
  "animations": {
    "name": "Robot rolls in",
    "durationMs": 4000,
    "loop": false,
    "keyframes": [
      { "layerId": "character", "property": "transform.x", "timeMs": 0, "value": -0.4, "easing": "ease-out" },
      { "layerId": "character", "property": "transform.x", "timeMs": 3000, "value": 0 },
      { "layerId": "character", "property": "opacity", "timeMs": 0, "value": 0 },
      { "layerId": "character", "property": "opacity", "timeMs": 800, "value": 1 }
    ]
  }
}
```

| `property` | Value |
|------------|-------|
| `opacity` | 0–1, replaces the layer's opacity |
| `transform.x`, `transform.y` | Offset from the layer's resting position as a fraction of the panel's width / height (`0.1` = 10 % right / down) |
| `transform.scale` | Scale factor around the layer's center (`1` = unchanged) |
| `transform.rotation` | Degrees clockwise around the layer's center |
| `blur` | Blur radius in px at a panel width of 1024 px (scaled with the rendered panel) |
| `brightness`, `contrast`, `saturate` | Multiplier (`1` = unchanged) |

A **camera move** travels from `startViewportRect` to `endViewportRect` (the part of the panel the reader sees, normalized to the panel box) over `durationMs`, eased by `easing`. A missing rect is the whole panel, so an end rect alone is a push-in and a start rect alone a pull-back. Players fit the rect into the panel box with a uniform scale — the artwork is never stretched — and move everything anchored to the artwork (layers, hotspots, speech bubbles) together; the panel box clips the result.

```json
{
  "animations": {
    "endViewportRect": { "x": 0.3, "y": 0.2, "w": 0.4, "h": 0.4 },
    "durationMs": 4000,
    "easing": "ease-in-out"
  }
}
```

Players that honour a reduced-motion preference skip the motion and show the end state.

#### Extras

`extras` holds bonus content: `cover`, `alt_cover`, `character_sheets`, `author_info`, `author_interviews`, `bonus_art`, `fan_art` and `behind_the_scenes`. `alt_cover` is one block or an array of blocks (several alternative covers). A character sheet names its character with `characterId`, or — for an ensemble sheet showing several characters — with `characterIds`:

```json
{
  "extras": {
    "alt_cover": [
      { "id": "cover-b", "title": { "en-US": "Variant cover B" }, "contentType": "image", "url": "covers/b.webp" },
      { "id": "cover-c", "title": { "en-US": "Variant cover C" }, "contentType": "image", "url": "covers/c.webp" }
    ],
    "character_sheets": [
      {
        "id": "cast",
        "title": { "en-US": "The cast" },
        "characterId": "ferdl",
        "characterIds": ["ferdl", "lena", "tobi"],
        "contentType": "image",
        "url": "extras/cast.webp"
      }
    ]
  }
}
```

#### Assets Catalog

Register all assets with variants for different formats:

```json
{
  "assets": {
    "base": {
      "imageBase": "https://cdn.example.com/comic/images/",
      "audioBase": "https://cdn.example.com/comic/audio/"
    },
    "catalog": [
      {
        "id": "img-alley",
        "category": "image",
        "variants": [
          {
            "src": "alley-2048.avif",
            "mime": "image/avif",
            "w": 2048,
            "h": 1536,
            "density": 2
          },
          {
            "src": "alley-1024.jpg",
            "mime": "image/jpeg",
            "w": 1024,
            "h": 768,
            "density": 1
          }
        ],
        "alt": { "en-US": "Dark city alley in the rain" }
      },
      {
        "id": "file-worksheet",
        "category": "file",
        "variants": [
          {
            "src": "worksheet-3.pdf",
            "mime": "application/pdf",
            "sizeBytes": 482133,
            "fileName": "Worksheet 3.pdf"
          }
        ]
      },
      {
        "id": "sfx-rain",
        "category": "audio",
        "role": "sfx",
        "variants": [
          {
            "src": "rain-loop.mp3",
            "mime": "audio/mpeg",
            "loop": true
          }
        ]
      }
    ]
  }
}
```

#### Asset URLs

`src`, `poster.src`, character `images.*`, extras `url`/`thumbnail` and every other asset reference may be absolute or relative. Consumers resolve a **relative** reference in this order:

1. `assets.base.<category>Base` for the asset's category (`imageBase`, `audioBase`, `videoBase`, `pluginsBase`, `filesBase`; vector assets use `imageBase`),
2. `assets.base.mediaBase`,
3. the URL the manifest document itself was loaded from — the same rule a browser applies to relative links in an HTML page.

Absolute URLs (including `data:` and `blob:`) are used as-is. A directory holding `panelwave.json` next to its asset files is therefore a complete, playable bundle without any `assets.base`; a CDN-hosted work declares one `mediaBase` and keeps its references short. Presigned or otherwise per-object URLs cannot share a base and stay absolute.

#### Paywall

`paywall.rules` gate content by entitlement. `scope` is `work`, `chapter`, `panel` or `extras` (all but `work` name their target in `refId`); `requireEntitlement` (required) and the CMS field `entitlementType` say what unlocks the rule (`free`, `subscription`, `purchase`, `age_gate`, or a custom product key); `ageGate` / `minimumAge` add an age check on top; `previewPanels` / `previewPanelCount` keep the first panels free. Since 1.6, a purchase rule can list every product that unlocks it — owning any one is enough — and `paywall.products` describes those products for the Buy options:

```json
{
  "paywall": {
    "products": [
      { "id": "premium-edition", "name": { "en-US": "Premium edition" }, "price": { "amount": 4.99, "currency": "EUR" } },
      { "id": "ch8-single", "name": { "en-US": "Chapter 8 only" }, "price": { "amount": 1.99, "currency": "EUR" } }
    ],
    "rules": [
      {
        "id": "pw-ch8",
        "scope": "chapter",
        "refId": "ch8",
        "requireEntitlement": "premium-edition",
        "entitlementType": "purchase",
        "requiredProductIds": ["premium-edition", "ch8-single"],
        "price": { "amount": 2.99, "currency": "EUR" }
      }
    ]
  }
}
```

#### Closing Page

Since 1.24.0 a work can end with a page from its creator. After the last panel the reader sees a thank-you, a call to support the work, share buttons, a newsletter invitation, a way to send feedback, links, and an invitation to build a work with PanelWave:

```json
{
  "closing": {
    "headline": { "en-US": "Did you enjoy it?" },
    "body": { "en-US": "This work is free. If it is worth something to you, support it with an amount of your choice." },
    "support": {
      "mode": "link",
      "url": "https://buy.stripe.com/…",
      "currency": "EUR",
      "tiers": [
        { "from": 0, "title": { "en-US": "Any amount" }, "perks": [{ "text": { "en-US": "Lasting access to the work" } }] },
        { "from": 6, "title": { "en-US": "From €6" }, "perks": [
          { "text": { "en-US": "The edition with sound" }, "state": "in_production", "expected": { "en-US": "Spring 2027" } }
        ] }
      ]
    },
    "share": { "text": { "en-US": "A short comic. Read it free:" } },
    "newsletter": { "mode": "link", "url": "https://example.org/newsletter" },
    "feedback": { "mode": "link", "url": "mailto:feedback@example.org" },
    "links": [{ "label": { "en-US": "My website" }, "url": "https://example.org" }],
    "madeWith": { "show": true }
  }
}
```

- **Not a panel.** The closing page has no graph node, no page, no page number and no place in progress. Players show it once, when the reader goes on from the last panel, in page view, panel view and the vertical scroll view; not in stage mode and not at the end of a chapter embed that ends before the work does.
- **Sections in a fixed order:** message (`headline`, `body`) → `support` → `share` → `newsletter` → `feedback` → `links` → `madeWith`. A section that is absent is off. `madeWith` (the invitation to build a work with PanelWave, linking to panelwave.org) shows unless `madeWith.show` is `false`. A work whose closing block is absent, empty or holds nothing but `madeWith` ends as before.
- **Support:** in `link` mode the button opens the creator's own payment page (`support.url`, or a step's own `url`); the player never handles money. In `checkout` mode the reader picks an amount on the page and the player hands it to the host. Amounts are in major units of `currency`. Up to four `tiers`, ascending by `from` (0 = any amount); a supporter gets the perks of every step their amount reaches. A perk can be `in_production` with an `expected` date; `productId` (checkout mode) names an entry of `paywall.products`.
- **Newsletter and feedback** are links (`mode: "link"`), or forms (`mode: "form"`) that the player shows only when its host handles them. A newsletter form needs `consent` and `privacyUrl`. Feedback goes to the work's team only.
- **Texts** are plain text with line breaks — no HTML, no markdown. **Addresses** are `https` only (feedback also `mailto:`).
- **Tracking:** `closing_view` (once per session) and `closing_action` (support, share, newsletter, feedback, link, made_with) join `tracking.eventWhitelist`.

Print and ebook exports may append a static version of the page with a QR code to the work's public address. Players before 1.24 ignore `closing`. A complete example is sample 29 (`closing_page`).

## Schema Reference

### Common Types

The schema defines several reusable types:

- **`Identifier`** - Alphanumeric IDs with dots, hyphens, colons (1-200 chars)
- **`LocaleCode`** - BCP-47 locale codes (`en-US`, `de-DE`)
- **`Uri`** - Absolute URI strings
- **`ColorHex`** - CSS hex colors (`#FF0000`, `#F00`)
- **`Timestamp`** - ISO 8601 date-time strings
- **`NormalizedNumber`** - Values between 0 and 1 (0%, 100%)
- **`NormalizedRect`** - Rectangle with `{x, y, w, h}` all normalized
- **`JsonLogic`** - JSON Logic expressions for conditions

### Transitions

Seven transition types with optional easing:

```json
{
  "type": "slide",           // none, cut, fade, slide, zoom, push, cover
  "dir": "left",             // left, right, up, down
  "durationMs": 500,
  "easing": "ease-in-out"    // linear, ease, ease-in, ease-out, ease-in-out
}
```

### Extension Fields

Custom properties prefixed with `x-` are allowed on the manifest root, on panels, on extras blocks, and (since 1.17) on footnotes and sources:

```json
{
  "x-custom-editor-state": { "collapsed": false },
  "x-plugin-data": { "pluginId": "mega-zoom", "config": {} }
}
```

## Version History

### 1.24.0 (Current)

Additive, backward-compatible with 1.23.0 — existing manifests remain valid unchanged.

- **Closing page** — top-level **`closing`** (`$defs/Closing` with `ClosingSupport`, `ClosingTier`, `ClosingPerk`, `ClosingShare`, `ClosingNewsletter`, `ClosingFeedback`, `ClosingLink`, `ClosingMadeWith`): a page from the creator after the last panel with a thank-you, a support call with steps and perks, share buttons, newsletter, feedback, links and the invitation to build a work with PanelWave. See [Closing Page](#closing-page).
- **Tracking events** `closing_view` and `closing_action` in `tracking.eventWhitelist`.

Players before 1.24 ignore both.

### 1.23.0

Additive, backward-compatible with 1.22.0 — existing manifests remain valid unchanged.

- **Reading arrows** — **`Page.readingArrows`** (`$defs/ReadingArrow`: `from`, `offset`, `angle`, `scale`): arrows on a page that lead from a panel to the next one in its reading order, drawn in page view and print. See [Reading Arrows](#reading-arrows).
- **`settings.typography.reading_arrow_style`** (`$defs/ReadingArrowStyle`: `shape`, `line`, `size`, `color`, `outlineColor`, `outlineWidth`) — one look for all arrows of the work.

Players before 1.23 ignore both.

### 1.22.0

Additive, backward-compatible with 1.21.0 — existing manifests remain valid unchanged.

- **Text panels** — a new layer kind **`displayText`** (`$defs/DisplayTextLayer`): words set as strong typography, given by role in required `texts` (`kicker`, `title`, `subtitle`, `body`, `attribution`, `number`); `purpose`, `styleRef`, `style`, `stripHeight`, `audioAssetId`. Fitted to its box, re-set for every box and language; a panel without artwork whose text block has no box takes the box of the view. Placeholders `{chapter.number}`, `{chapter.title}`, `{work.title}`. See [Text Panels and Text Blocks](#text-panels-and-text-blocks).
- **The text panel sheet** — `settings.typography.display_style` (the work's base) and `settings.typography.displayStyles` (named designs), of the new **`$defs/DisplayStyle`** / `DisplayStyleOverride` / `DisplayRoleStyle` / `DisplayRole`.
- **`Chapter.numbered`** (default `true`) — `false` leaves a prologue, an epilogue or an interlude out of the chapter numbering.
- **`LayerCommon.x`** now states the reference space of a text panel.

Players before 1.22 skip `displayText` layers, so a text panel is an empty panel there.

### 1.21.0

Additive, backward-compatible with 1.20.0 — existing manifests remain valid unchanged.

- **Bold and italic in balloon text** — `**bold**` and `*italic*` marks in **`SpeechBubble.text`**, lettered in the bold / italic cut of the balloon font. See [Bold and Italic in Balloon Text](#bold-and-italic-in-balloon-text).

Players before 1.21 letter the marks as asterisks. A text that used asterisks around a word before (`*sigh*`) now letters it in italic, without the asterisks; write `\*sigh\*` to keep them.

### 1.20.0

Additive, backward-compatible with 1.19.0 — existing manifests remain valid unchanged.

- **Vertical scroll view** — **`FormatPreset.scrollView`**, **`scrollGap`** and **`startView`**, and **`PanelFormatView.scrollGapBefore`**: a webcomic reading view on phones and tablets, the panels full width one below the other. See [Vertical Scroll View](#vertical-scroll-view).
- **`tracking.eventWhitelist`** gains `view_change`.
- **Balloon size for low-vision readers** — **`settings.ui.balloonSizeDefault`** and **`settings.ui.showBalloonSizeToggle`**: larger balloons in panel view on tablets and larger. See [Balloon Size (Low Vision)](#balloon-size-low-vision).

Players before 1.20 ignore the new fields; their readers keep page and panel view and normal balloons.

### 1.19.0

Additive, backward-compatible with 1.18.0 — existing manifests remain valid unchanged.

- **Spoken panel descriptions** — **`AccessibilityHints.audioAssetId`**: the spoken version of `Panel.accessibility.alt`, an audio catalog item that reads the description aloud (usually one source per locale). See [Panel Descriptions](#panel-descriptions).
- **Audio role `description`** in every audio role list: catalog audio items, `Panel.audio` and timeline tracks.
- **`settings.ui.descriptionsDefault`** (default `false`) and **`ui.controls.showDescriptionsToggle`** (default `false`) — the reader's Describe-panels toggle, separate from Voices.
- **`Panel.accessibility`** is now described: `alt` is the panel's accessible name, used as its `aria-label` / image `alt`, with the alt text of the panel's main image as fallback.
- **`meta.voice_credits`** — voices from a voice library that the work's audio uses, each with its owner (`name`, `owner`, `url`, `library`, `locales`). Players list them with the sound credits.
- **`tracking.eventWhitelist`** gains `descriptions_toggle`, and the two toggle events players already sent without a whitelist entry: `voices_toggle` (1.12) and `footnotes_toggle` (1.17).

Players before 1.19 ignore the new fields; their readers get no spoken descriptions, and screen readers still read `alt` where the player used it.

### 1.18.0

Additive, backward-compatible with 1.17.0 — existing manifests remain valid unchanged.

- **Sound effects** — a new layer kind **`sfx`** (`$defs/SfxLayer`): a word as display lettering with an optional sound. Required `text` (LocalizedString); `styleRef`, `style`, `fit` (`contain` | `stretch`), `showAtMs`, `assetId`, `gain`, `soundOffsetMs`, `alt`. The lettering is fitted to the layer box — there is no font size. See [Sound Effects](#sound-effects).
- **The SFX style sheet** — `settings.typography.sfx_style` (the work's base style) and `settings.typography.sfxStyles` (named styles), both of the new **`$defs/SfxStyle`** / `SfxStyleOverride` (face, fill and gradient, two outlines, shadow or 3-D block, bend, wave, growth, slant, jitter, entrance; lengths in em).
- **`AssetCommon.attribution`** — where a file comes from and under which licence, with `required: true` for licences that demand a credit (CC BY).
- **`meta.ai_disclosure.areas.sound`** — the craft area for sounds.
- **`LayerCommon.rotation`** is now described: a static rotation in degrees about the centre of the layer's box, for every layer kind. The field has been in manifests since 1.0; players before the 1.18 release ignored it.

Players before 1.18 skip `sfx` layers (the rule for unknown layer kinds) and so play none of their sounds; sounds in `Panel.audio` are untouched.

### 1.17.0

Additive, backward-compatible with 1.16.0 — existing manifests remain valid unchanged.

- **`Panel.footnotes`** (new `$defs/PanelFootnote`, at most 20 per panel) — notes and source references readers open from a numbered mark: a note (`text`), a free-text source (`kind: "source"`, `text`) or a listed source (`sourceId` + optional `locator`, the place in the source). Optional `url` (http/https). The mark sits on the speech bubble `bubbleId`, else at `anchor`, else in the panel corner. Numbers are derived and run through the chapter in the reading order of the page format being shown or printed. Not part of `PanelPartial`: variants keep the panel's footnotes.
- **Top-level `sources`** (new `$defs/Source`) — the work's source list: `id`, `citation` (LocalizedString), optional `name` (short form) and `url`.
- **`settings.ui.footnotesDefault`** (default `true`) and **`ui.controls.showFootnotesToggle`** (default `true`) — the reader's toggle that hides or shows the marks.
- **`tracking.eventWhitelist`** gains `footnoteOpen`.

Players before 1.17 ignore the new fields and show no footnotes.

```json
"footnotes": [
  { "id": "fn-1", "sourceId": "src-hopkins", "locator": { "en-US": "p. 45" }, "bubbleId": "sb-1" },
  { "id": "fn-2", "anchor": [0.72, 0.31], "text": { "en-US": "The poster is the one from chapter 1." } }
]
```

- **Balloon styles** — a second axis next to `balloonType`: the type says what kind of utterance a balloon is (and its shape), the style how that shape is inked. Every style works with every type. Three optional fields on `BalloonConfig` and `BalloonConfigOverride`, so they pass through the whole cascade (work `balloon_config` → character → preset → bubble):
  - **`strokeStyle`** — `solid` (default), `dashed`, `dotted` (dots of the line width), `brush` (a line of varying width, like a broad nib), `rough` (hand-drawn, slightly uneven; the fill follows it), `none`. A `whisper` breaks the line of any style into dashes. Brush and rough lines are seeded by the bubble id, so every renderer draws the same line.
  - **`fillFade`** (0–40 px, default 0) — a soft edge: the fill fades into the artwork across this band around the outline. Cut edges of Panel Top captions stay crisp.
  - **`fillOpacity`** (0–1, default 1) — a see-through fill; line and lettering stay opaque.
- **`strokeWidth: 0`** draws no line (allowed since 1.0; renderers drew 2 px before).
- **Web fonts in the manifest** — a new catalog category **`font`** (`$defs/AssetCatalogItemFont`): a `family` name (letters, digits, space, `.`, `_`, `-`; no quotes or commas) and `variants[]` of **`$defs/FontVariant`** (`src`, `format` `woff2` | `woff`, `sizeBytes`, `sha256`); `assets.base.fontsBase` for relative `src`. A player registers each font under its family (normal weight, upright) before it draws text — unless the host page already declares that family — and may download the file only when text uses it. Every font field (`BalloonConfig.fontFamily`, `TextStyle.font`, `LayerCommon.fontFamily`, `ThemeFont.family`) names the font by family, always with a fallback (`"'Kalam', 'Comic Neue', sans-serif"`). Players before the 1.17 release skip the item and letter in the fallback.
- Players before the 1.17 release ignore the style fields and draw a solid line: readable, only plainer.

```json
{ "id": "mo", "name": { "en-US": "Mo" }, "balloonConfig": { "strokeStyle": "brush", "strokeWidth": 2.5 } }

{ "id": "b7", "characterId": "mo", "text": { "en-US": "Not again." },
  "shape": { "x": 0.1, "y": 0.1, "w": 0.3, "h": 0.2 },
  "balloonConfig": { "balloonType": "thought", "strokeStyle": "none", "fillFade": 12 } }
```

### 1.16.0

Additive, backward-compatible with 1.15.0 — existing manifests remain valid unchanged.

- **`ScrollTextLayer.layout`** — `box` (default, unchanged: the text scrolls inside the widget box at the widget text size) or `reading`: a page of text. Book-size type that follows the page format, at most ~70 characters per line, two columns when the box is landscape and two columns fit, otherwise one centred column (full width on phones). Text that does not fit scrolls on screen and shrinks to fit in print.
- **Thematic break in the Markdown subset** — a line with only `---`. In the reading layout's two columns the next column starts there; otherwise it is a short divider.
- **Print** (`print: "card"`): a `scrollText` prints its text laid out in its box (any layout), shrunk to fit; only what still does not fit continues online.

```json
{
  "kind": "scrollText",
  "id": "ly-prose",
  "x": 54.6, "y": 30.7, "width": 1711.2, "height": 962.6,
  "format": "markdown",
  "layout": "reading",
  "styleRef": "prose",
  "text": { "en-US": "## The Wooden Horse

For ten years …

---

In the morning the camp was gone. …" }
}
```

### 1.15.0

Additive, backward-compatible with 1.14.0 — existing manifests remain valid unchanged.

- **Distribution metadata in `meta`** (all optional): `subtitle` and `synopsis` (LocalizedString; `description` stays the long text), `format`, `publication_type`, `release_kind`, `genres[] { code, primary? }` (≤ 5, codes of the PanelWave vocabulary, which follows roadbeat's comic genre codes), `keywords { locale: string[] }` (≤ 7 per language), `rating { code: E|T|M|A, min_age?, regional[]?, warnings[]? }` (`age_rating` stays and carries the same code), `series_info { id, title, number?, display?, volume?, url? }` (the `series` string stays), `identifiers[] { system, value, edition? }`, `publisher_info`, `license_info` (the strings stay), `original_language`, `translation`, `ai_disclosure` and `facts`. `creators[]` gains `role_code` (craft role code; `role` stays the display text).
- **`$defs/AiDisclosure`** — per craft area (`script`, `lineArt`, `colouring`, `lettering`, `cover`, `translation`, `voices`, `music`, `animation`) one level: `none`, `assisted` (human-made, AI refined), `generated_edited` (AI first version, substantially reworked) or `generated`; `declared: false` means not answered yet; an optional public `statement`.
- **`$defs/WorkFacts`** (`meta.facts`) — computed when a release is frozen, never typed: chapter, panel and page counts, reading minutes, `features[]` (`branching`, `variables`, `hotspots`, `audio`, `voice`, `video`, `animation`, `widgets`), `content_hash`.
- **New top-level `distribution`** — `canonical` (the interactive edition's home), `listing { id, channel }` in channel-scoped manifests, `terms` (`$defs/DistributionTerms`: who may list and embed the work, purchase rules with `max_channel_fee_bps`, preview, attribution, contact), `checkout`, `unlock`, `editions[] { locale, url }` and `integrity` (signed packages). Allows `^x-` properties for channel-specific data. Players ignore it until they use it.

```json
"meta": {
  "synopsis": { "en-US": "A night-shift nurse finds a door that was not there yesterday." },
  "genres": [{ "code": "mystery", "primary": true }, { "code": "supernatural" }],
  "keywords": { "en-US": ["hospital", "night shift", "interactive comic"] },
  "rating": { "code": "T", "min_age": 12, "warnings": ["death"] },
  "series_info": { "id": "night-shift", "title": { "en-US": "Night Shift" }, "number": 3 },
  "ai_disclosure": { "declared": true, "areas": { "translation": "generated_edited" } }
},
"distribution": {
  "canonical": "https://read.panelwave.org/team/night-shift-3",
  "terms": { "listing": "listed_channels", "embedding": "anywhere", "purchase": { "max_channel_fee_bps": 1500 } }
}
```

### 1.14.0

Additive and relaxing, backward-compatible with 1.13.0 — existing manifests remain valid unchanged.

- **Panel borders** — new `$defs/PanelBorderStyle` `{ color, thickness, style, radius }`. `settings.typography.panel_border_style` now refers to it, and the new **`Panel.border`** overrides the work's style field by field (fields left out inherit; `thickness: 0` or `style: "none"` = no border for that panel). Styles gain **`double`**, **`rough`** (hand-inked, wobbly) and **`wavy`** (dream/cloud outline); the new **`radius`** rounds the corners of every style. `thickness` relaxes from integer to number (0–10).
- **Players now draw the border** in page, panel and canvas view and in print. Lengths are px of the page's output-format frame (A4 portrait 794×1123, …) and scale with the page; the line lies inside the frame and above the artwork and balloons; a radius, `rough` and `wavy` clip the artwork to the outline. A work without a `panel_border_style` gets the format default **#000000, 2, solid, radius 0** — players before 1.14 drew no configured border at all.

### 1.13.0

Additive and relaxing, backward-compatible with 1.12.0 — existing manifests remain valid unchanged.

- **Framed page placements** — a page placement's `vx`/`vy`/`vw`/`vh` quartet is the **frame**: the window of the panel's image box (`x`/`y`/`w`/`h`, which keeps the artwork's aspect ratio) that the page shows, at `(x + vx·w, y + vy·h, vw·w, vh·h)`. Players crop to the frame on **every** screen size (player 1.5–2.0 cropped on phones only) and the CMS editor shows the frame, so an author can enlarge and move the artwork behind a fixed frame, per format. To allow that near the page edge the image box may now leave the page: `x`/`y` down to **−9** (was 0) and `w`/`h` up to **10** (was 2). The frame itself must stay on the page — not expressible in JSON Schema; the CLI's `validate` and the CMS check it. No new field.

### 1.12.0

Additive, backward-compatible with 1.11.0 — existing manifests remain valid unchanged.

- **Spoken lines** — the convention for per-language voice on a speech bubble is spelled out: `SpeechBubble.audioAssetId` names one audio asset whose `AudioVariant`s carry a `locale` each; players narrow them to the reader's language like image variants and play the line when the balloon appears (`showAtMs`), one bubble after another. No new field on the bubble — `AudioVariant.locale` exists since 1.0.
- **`settings.ui.voicesDefault`** — initial state of the reader's new Voices toggle (off by default; a work with spoken lines sets it on): spoken lines and voiceover tracks. The Speech toggle only hides the balloons, so a reader can listen without reading. **`settings.ui.controls.showVoicesToggle`** hides the control. Players before 1.12 ignore both and keep gating voiceover audio by the speech toggle.

### 1.11.0

Additive, backward-compatible with 1.10.0 — existing manifests remain valid unchanged.

- **`ImageVariant.locale`** — per-language artwork: an image asset can list language versions of itself (a sign, a title card, lettering drawn into the image), each with its own width ladder if needed. Players narrow the variants to the reader's language (exact locale → same base language → variants without `locale` → `meta.default_locale` → all) before choosing by width or density. Older players ignore the field and pick among all variants, so the language-neutral variants should come first.
- **Longer balloon tails** — `BalloonConfig.tail.length` (and the per-bubble override) now allows up to 2000 px instead of 500, so a balloon can point at a speaker across a wide panel. Renderers already drew any length; only validation changes.

### 1.10.0

Additive, backward-compatible with 1.9.0 — existing manifests remain valid unchanged.

- **Content widget layers** — five new `Layer` kinds, all with the shared `WidgetLayerCommon` fields (`title`, `appearance`, `themeOverrides`, `print`: `card` / `hide` in print renders) and required `width` / `height`: `download` (`DownloadLayer`: file card with icon, localized `fileName`, size, `description`), `audioPlayer` (`AudioPlayerLayer`: visible player with waveform and seeking, `duckMusic`; distinct from `kind: "audio"` background audio, which keeps autoplaying), `videoPlayer` (`VideoPlayerLayer`: poster or button opening a modal player, `trigger`, `autoplayInModal`), `scrollText` (`ScrollTextLayer`: localized `text`, `format` `plain` / safe-subset `markdown`, `styleRef` / `style`) and `iframe` (`IframeLayer`: https-only `src`, required `title`, `allow` allowlist, `sandbox` presets, `lazy`, `showOpenLink`).
- **`file` asset category** — `AssetCatalogItemFile` with `FileVariant` (`src`, `mime`, `sizeBytes`, `fileName`, `sha256`, `locale`); `assets.base.filesBase`.
- **`AssetCatalogItemAudio.waveform`** — 16–1024 normalised peak amplitudes (0..1) evenly spaced over `durationMs`, drawn by audio player widgets.
- **`ui.theme`** (`UITheme`) — `mode`, `colors` (`ThemeColors`, 14 tokens; `backdrop` accepts `#rrggbbaa` via the new `ColorHexAlpha`), `fonts.ui` / `fonts.body` (`ThemeFont`), `shape` and `density`. It styles the widgets, the video modal, action modals, choice buttons, the branch chooser and toasts; missing colours derive from `ui.branding`.
- **`tracking.eventWhitelist`** — `download`, `widgetPlay`, `widgetOpen`.
- **`SpeechBubble.showAtMs`** — timed balloons: integer 0–120 000 ms on the panel's clock (default 0 = with the panel). The clock of a panel with an on-view video starts when the video starts playing and pauses with it; other panels start it when the panel is shown. Later balloons fade in at their time and stay; reduced motion and print show all balloons. Older players ignore the field and show every balloon at once.
- `Layer` now states that consumers must skip layer kinds they do not know and render the rest.

### 1.9.0

Additive, backward-compatible with 1.8.0 — existing manifests remain valid unchanged.

- `tracking.eventWhitelist`: added `paywallAction` — emitted by the player when the reader acts on a paywall gate (`purchase` / `subscribe` / `login` / `dismiss`, with the blocking rule, its scope and the chosen product). It is the click-side counterpart of `paywall_view` (the gate being shown), so a whitelist that lists both lets analytics measure paywall conversion; a whitelist without it keeps filtering the event client-side as before. The name is camelCase like the video events because it matches the event the player emits (the enum's older entries stay snake_case).

### 1.8.0

Additive, backward-compatible with 1.7.0 — existing manifests remain valid unchanged.

- **Balloons grow with their text** — `BalloonConfig.maxWidth` / `maxHeight` are now defined as the balloon's **authored size** (the size it has when its text fits, and the floor a renderer never goes below). When the active language's text needs more room, a renderer **grows** the body — proportionally first (same aspect ratio, up to 2× per side), then in height — and keeps the tail tip on the speaker, so a longer German line still fits the balloon authored in English. Before 1.8.0 renderers drew exactly `maxWidth × maxHeight` and let longer text spill.
- **`BalloonConfig.textFit`** / **`BalloonConfigOverride.textFit`** (optional, `"grow"` | `"fixed"`, default `grow`): opt a work, character, preset or single bubble out of growth (`fixed` = the pre-1.8 fixed box).
- **`SequenceAudioTrack.span`** (optional, `"custom"` | `"page"` | `"chapter"` | `"work"`, default `custom`; added later within 1.8.0, additive): how long a timeline track lasts as authored. `page` / `chapter` tracks carry their resolved `startTime` / `duration` and `startPanelId` / `endPanelId`; a `work` track (music for the whole story) lives in the first chapter and **keeps playing across chapter boundaries** until `endPanelId` (or the last panel) instead of stopping at its chapter's end.

### 1.7.0

Relaxing, backward-compatible with 1.6.0 — existing manifests remain valid unchanged.

- **`Graph.edges` may be empty**: `minItems` dropped from 1 to 0. `edges` is still required, but a single-panel chapter (or a chapter without branching) can now write `"edges": []`. The player follows the chapter's reading order when it has no edges.
- **Edges into another chapter (clarification)**: an edge's `to` and a hotspot `goTo`'s `to` may name a panel of any chapter of the work; `entry` and `from` stay within the chapter. Players continue in the target's chapter. Nothing changes structurally — earlier wording implied that `to` had to be in the same chapter.
- **`x-` extension properties on panels and extras**: `^x-` properties are now allowed on `Panel` and on `ExtraBlock` (and therefore `ExtraCharacterSheet`), not only on the manifest root. Example: server-side paywall views mark stripped panels with `"x-locked": true`.
- **`Edge.label`** (optional `LocalizedString`): the reader-facing text of a path — players show it on branch-chooser buttons. Before 1.7.0 editors had to hide choice labels in editor metadata (`Edge.mutations`).
- **`Hotspot.display`** (optional, `auto` | `button` | `area`, default `auto`): `area` is an invisible click area over the artwork (the label is only its accessible name), `button` shows the label as a button, `auto` shows buttons when the panel's `goTo` hotspots lead to two or more panels (a choice) and areas otherwise.
- **`BalloonConfig.textColor`** (optional CSS hex, default `#000000`; also on `BalloonConfigOverride`, so presets, characters and single balloons can set it): the lettering colour — e.g. amber on-screen text on a dark fill.
- **Variable ids may contain underscores**: `VariableDefinition.id` now matches `^[a-zA-Z0-9][a-zA-Z0-9_]*(\.[a-zA-Z0-9_-]+)*$`, so snake_case names like `trust_jonas` are valid. Every id that was valid before stays valid.

### 1.6.0

Additive, backward-compatible with 1.5.0 — existing manifests remain valid unchanged. Lets a purchase rule name **several unlocking products**, lets the manifest describe those products for the reader, and adds **layer keyframe animations**, **several alternative covers** and **ensemble character sheets**.

- **`PaywallRule.requiredProductIds`** (optional, unique `Identifier[]`, at least one item): the products (ids from the host's product catalogue) that unlock a purchase rule. A reader satisfies the rule when they own **at least one** of the listed products, and players offer one Buy option per listed product. Other rule kinds ignore it.
- When the field is absent, the pre-1.6 behaviour is unchanged: `requireEntitlement` is the only product hint (a value that is not an entitlement type name names the single product to offer), and a reader that cannot resolve it treats any purchase as satisfying the rule. Exporters that target pre-1.6 players should keep `requireEntitlement` set to the first listed product.
- **Layer keyframe animations** — `PanelAnimations` gains optional `keyframes` (array of `AnimationKeyframe`: required `layerId`, `property`, `timeMs`, `value`; optional `id`, `easing`), `loop` and `name`. Animatable properties: `opacity`, `transform.x`, `transform.y`, `transform.scale`, `transform.rotation`, `blur`, `brightness`, `contrast`, `saturate` (units in [Panel Animations](#panel-animations)). The camera-move fields (`startViewportRect`, `endViewportRect`, `durationMs`, `easing`) are unchanged; players that do not know keyframes ignore them and show the static panel.
- **Several alternative covers** — `extras.alt_cover` accepts one `ExtraBlock` (as before) or a non-empty array of them. Exporters emit the single-object form when there is exactly one cover, so manifests with one alternative cover are unchanged.
- **Ensemble character sheets** — `ExtraCharacterSheet` accepts `characterIds` (non-empty, unique `Identifier[]`) next to `characterId`; at least one of the two is required. `characterIds` is the authoritative list when present; exporters keep `characterId` set to its first entry for consumers that only read the single id.
- **`paywall.products`** (optional array of `PaywallProduct`: required `id`, optional `name` and `description` as `LocalizedString`, `price` `{ amount, currency }`, `type` `purchase` | `subscription`): display information for the products and subscription tiers the rules sell. Rules reference entries by id through `requiredProductIds`, `requireEntitlement` (a product key) or `subscriptionTiers`; players label each Buy / Subscribe option with the entry's localized name, description and price, falling back to the rule's `name` / `price`, then to the bare id. Entries are informational — the rules decide what unlocks what, and the host's checkout stays the authority on the charged price. Ids should be unique (application-level rule).

### 1.5.0

Additive, backward-compatible with 1.4.0 — existing manifests remain valid unchanged. Adds the authoring metadata a **portable work archive** needs, so a whole work (manifest + assets) can be exported as one zip and re-imported into another team or PanelWave system without losing its asset-library structure or translation state. Both additions are authoring metadata: rendering consumers may ignore them.

- **`assets.folders`** (optional array of `AssetFolder`: `id`, `name`, optional `parentId`, `order`): the asset-library folder tree.
- **`folderIds`** on every asset catalog item (optional, unique `Identifier[]`): the folders an asset is filed under (n:m).
- **`localization`** (optional top-level block): translation workflow state — `locales` (`code`, `isDefault`, `isActive`), `entries` (`key`, `defaultText`, `category`, `context`, `isStale`, per-locale `values` with `text` and a `machine` flag) and `glossary` (`term`, `caseSensitive`, per-locale `translations`).

### 1.4.0

Additive, backward-compatible with 1.3.0 — existing manifests remain valid unchanged. Introduces the **infinite canvas**: a chapter's panels can be placed on one continuous world-space plane and read via an authored camera that travels along the existing graph (a single-column layout yields a webtoon-style vertical experience from the same model). See the [infinite canvas docs](https://docs.panelwave.org/concepts/infinite-canvas) for the concept.

- **`Chapter.canvas`** (optional `CanvasLayout`): world-space `placements` (map of panel id → `CanvasPlacement`), optional `background` (color / tiled asset), `camera` policy (`fitMode`, `overview.maxZoomOut`, `freeRoam: off | between-moves | always`, `bounds`), and presentational `decorations`. **World units: 1 unit = 1 CSS pixel at zoom 1.0**; coordinates are unbounded, negatives allowed. Panel-internal coordinates (layers, bubbles, hotspots) are untouched — placements only frame the panel on the plane.
- **`CanvasPlacement`**: `x`/`y`/`w`/`h` (world units), optional `z`, `r` (degrees), `origin`, `enterFraming` (panel-relative `NormalizedRect` the camera frames on arrival), `revealMode` (`always` | `on-approach` | `on-visit` — spoiler protection at overview zoom).
- **`Edge.cameraMove`** (optional `CameraMove`): camera travel for canvas view — `path` (`direct` | `arc` | `waypoints` + `WorldPoint[]`), `zoomProfile` (`hold` | `pull-back` | `dive`), `durationMs`, `easing`, `reducedMotionFallback` (a `Transition` used when the reader prefers reduced motion). Inheritance mirrors `defaultTransition`: edge → `settings.outputPresets[format].defaultCameraMove` → built-in direct/hold/800ms/ease-in-out.
- **`FormatPreset.canvasView`** (boolean, default `false`) and **`FormatPreset.defaultCameraMove`**: canvas view renders only when the active format enables it **and** the chapter has a `canvas`; otherwise players fall back to panel view unchanged. Print formats ignore `canvas` — `pages` remain the print model.
- **The graph remains the trail**: `canvas` adds *where panels sit*, never *what comes next*. Branching, conditions, variables, paywalls and analytics are unaffected; screen readers keep using the graph linearization (canvas is presentational).
- Semantic rules (application-level, beyond JSON Schema): every `placements` key must exist in the chapter's `panels` (CLI: error); every panel reachable from `graph.entry` should have a placement when `canvas` is present (CLI: warning); very large canvases (> 150 placed panels) get a performance warning.

### 1.3.0

Additive, backward-compatible with 1.2.0 — existing manifests remain valid unchanged. Introduces **reusable style presets** ("CSS classes" for the manifest): shared styling is defined once under `settings.typography` and referenced by name, so restyling a whole album means editing one preset instead of hundreds of inline blocks.

- **`settings.typography.textStyles`** (map of name → `TextStyle`): named text style presets. `TextLayer` gains **`styleRef`** referencing a key. Resolution cascade: work typography defaults → preset → inline `style` (inline fields win field-by-field).
- **`settings.typography.balloonPresets`** (map of name → `BalloonConfigOverride`): named balloon presets. `SpeechBubble` gains **`styleRef`** referencing a key, slotted into the existing balloon cascade: work `balloon_config` → character `balloonConfig` → **preset** → inline `balloonConfig` (inline fields win).
- `TextLayer.style` is now the shared `$defs/TextStyle` definition (same shape as before; also used by the preset map).
- **`balloonType: "narrator"`**: new tenth balloon type — a sharp-cornered caption box for narrator/caption text (available in `BalloonConfig` and `BalloonConfigOverride` alongside `normal`, `rectangle`, `cutTop`, `cutTopRight`, `cutTopLeft`, `thought`, `shout`, `whisper`, `connector`).
- **Unknown `styleRef`s are ignored** by consumers (render as if unset); authoring tools should warn about dangling references.
- **The speech toggle is now implicit**: every speech bubble is inherently subject to the reader's global speech toggle (initial state: `settings.ui.speechDefault`); the player ANDs the toggle on top of any `visibleIf`. Manifests must no longer carry per-bubble `visibleIf: {"var": "prefs.speech"}` boilerplate — `visibleIf` is reserved for actual story logic (e.g. the clue bubbles in sample 09). Previously, forgetting the boilerplate on one bubble silently made it immune to the toggle.
- `tracking.eventWhitelist`: added `work_complete` — emitted by the player when the reader reaches an end panel (a panel with no outgoing edges); analytics consumers treat it as a completed read-through.

### 1.2.0

Relaxing, backward-compatible with 1.1.0 — existing manifests remain valid unchanged. This release lets exporters write leaner manifests by omitting derivable/default values ("free wins"):

- **`mime` is now optional** on `ImageVariant`, `AudioVariant`, `VideoVariant`, `SubtitleVariant` and `VectorVariant`. When omitted, consumers derive the MIME type from the `src` file extension: `png`/`jpg`/`jpeg`/`webp`/`gif`/`avif`/`svg` → `image/*`, `mp3` → `audio/mpeg`, `m4a` → `audio/mp4`, `ogg`/`wav` → `audio/*`, `mp4`/`webm` → `video/*`, `m3u8` → `application/vnd.apple.mpegurl`, `pdf` → `application/pdf`, `vtt` → `text/vtt`, `srt` → `application/x-subrip`. Query strings/fragments are ignored. `mime` **must** still be written when the `src` has no recognizable extension or the actual type differs from the derivation.
- **`Edge.transition` inheritance clarified**: an edge without a `transition` inherits the active output format's `settings.outputPresets[format].defaultTransition`; if no preset defines one, the player falls back to a plain cut. Exporters should only write transitions that differ from the format default.
- **Export discipline for schema defaults** (no schema change, now the documented convention): exporters should omit values equal to schema defaults — notably `Panel.shareable: true`, `ExtraBlock.shareable: true`, and placement `z: 0` / `r: 0`. The umbrella repo's `normalize-samples.js` applies these rules to existing manifests.

### 1.1.0

Additive, backward-compatible with 1.0.0 — existing manifests remain valid unchanged.

- `VideoLayer`: added `playMode` (`once` | `loop` | `pingpong` | `loop-from`, default `once`), `loopFromMs` (loop re-entry point in ms, only meaningful for `playMode: "loop-from"`), and `startMode` (`on-view` | `on-hover` | `on-click`, default `on-view`).
- `VideoVariant`: added `direction` (`forward` | `reverse`, default `forward`) to mark pre-rendered time-reversed encodes used for smooth ping-pong playback.
- `settings.ui`: added work-level defaults `videoPlayModeDefault`, `videoStartModeDefault`, `videoMutedDefault`, cascading to per-layer overrides (same pattern as balloon config).
- **Legacy field mapping** (`autoplay`/`loop` → `startMode`/`playMode`): the schema 1.0 fields `VideoLayer.autoplay` and `VideoLayer.loop` remain valid and are not deprecated. Precedence when both old and new fields are present:
  - `loop: true` is interpreted as `playMode: "loop"` **only when `playMode` is absent**. If `playMode` is present, it always wins.
  - `autoplay: true` is interpreted as `startMode: "on-view"`; explicit `autoplay: false` is interpreted as `startMode: "on-click"` — **only when `startMode` is absent**. If `startMode` is present, it always wins.
  - Consumers (player, CMS) apply this mapping at read time; the CMS only writes the new fields going forward.
- `loopFromMs` constraint `startAtMs <= loopFromMs < asset.durationMs` is a semantic rule documented in the field description — JSON Schema cannot express this cross-field/cross-asset constraint structurally; validate it in application code.
- `AssetCatalogItemVideo`: added optional `poster` (`VideoPoster`: required `src`, optional `mime` matching `^image\/`, optional `w`/`h`) — a poster/preview frame shown before playback starts, e.g. for click-to-play and reduced-motion presentations.
- `VideoLayer`: added `controls` (boolean, default `false`) to show native video controls.
- `tracking.eventWhitelist`: extended with `videoPlay`, `videoPause`, `videoEnded`, `videoLoop` (camelCase, matching the events the player emits — note the enum's older entries are snake_case; that pre-existing inconsistency is unchanged here).

### 1.0.0

- Initial public release
- Support for panels, chapters, graph-based flow
- Asset catalog with image/audio/video/subtitle variants
- Variable system with JSON Logic conditions
- Multilingual support with locale fallbacks
- Output format presets for web, print, and video
- Paywall and entitlement definitions
- Tracking and analytics configuration
- Plugin system support
- Accessibility hints and features

## Related Resources

### Official Repositories

- **Player**: [github.com/panelwave/player](https://github.com/panelwave/player) — open-source Angular player, on npm as [`@panelwave/player`](https://www.npmjs.com/package/@panelwave/player) ([live demo](https://read.panelwave.org/peoplegraphics/47c9ebf3-6f56-4a4d-a75c-fe8c060df192))
- **Types**: [`@panelwave/types`](https://www.npmjs.com/package/@panelwave/types) ([source](https://github.com/panelwave/packages/tree/master/packages/types)) — full TypeScript interfaces for type-safe development
- **CLI**: [`@panelwave/cli`](https://www.npmjs.com/package/@panelwave/cli) ([source](https://github.com/panelwave/packages/tree/master/packages/cli)) — validate, bundle, diff, and upgrade manifests from the command line; bundles a copy of this schema
- **Examples**: the player's demo manifests live in [panelwave/player](https://github.com/panelwave/player/tree/master/projects/demo/src/assets); a public samples repository is planned

### Documentation

- **Website**: [panelwave.org](https://panelwave.org)
- **Specification**: [docs.panelwave.org/spec](https://docs.panelwave.org/spec) tbd
- **Plugin API**: [docs.panelwave.org/plugins](https://docs.panelwave.org/plugins) tbd
- **Migration Guide**: [docs.panelwave.org/migration](https://docs.panelwave.org/migration) tbd

### Community

- **Discord**: [discord.gg/panelwave](https://discord.gg/panelwave) tbd
- **Forum**: [community.panelwave.org](https://community.panelwave.org) tbd
- **Twitter**: [@panelwave](https://twitter.com/panelwave) tbd

## Contributing

This schema repository is the source of truth for the PanelWave format. We welcome:

- **Bug reports** - Schema validation issues or incorrect definitions
- **Enhancement proposals** - RFC process for new features
- **Clarifications** - Improve descriptions and examples

### Proposing Changes

1. Open an issue describing the problem or enhancement
2. For breaking changes, create an RFC in `/rfcs` directory
3. Discuss with maintainers and community
4. Submit a pull request with schema updates and tests
5. Update version following semantic versioning

### Schema Evolution

- **Patch versions** (1.0.x) - Clarifications, non-functional changes
- **Minor versions** (1.x.0) - Backward-compatible additions
- **Major versions** (x.0.0) - Breaking changes

Deprecated fields are marked with `"deprecated": true` and remain for at least one major version.

## Architecture Principles

PanelWave's schema design follows these principles:

### Simplicity

- Human-readable and writable JSON
- String IDs instead of array indices
- Optional fields only when truly optional

### Extensibility

- `x-` namespace for custom properties
- Plugin system for specialized content
- Forward-compatible with unknown fields

### Robustness

- Fallback mechanisms for locales and assets
- Graceful degradation via conditions
- Memory budgets and performance hints

### Openness

- Public schema in version control
- No proprietary dependencies
- Export-friendly structure

## Use Cases

### Web Comics with Motion

Add parallax layers, zoom animations, and ambient audio to create cinematic web comics that adapt from mobile to desktop.

### Branching Interactive Fiction

Build decision trees with variables and conditions. Readers make choices that shape the narrative path.

### Multilingual Publishing

Author once, publish in multiple languages with localized text, audio, and assets. Automatic fallback handling.

### Print and Video Export

Single source for web, print (A4/US), and video (16:9) outputs with format-specific layouts.

### Educational Content

Interactive training materials with decision scenarios, assessments, and detailed analytics on learner paths — with worksheets to download, audio and video to play on demand, longer background texts and embedded quizzes or maps (content widget layers, 1.10.0).

### Premium Content Distribution

Gate content by chapter, panel, or extras. Support subscriptions, one-time purchases, and age restrictions.

## License

### Schema Files

The JSON Schema files in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You are free to:
- **Share** - Copy and redistribute the material
- **Adapt** - Remix, transform, and build upon the material

Under the following terms:
- **Attribution** - Give appropriate credit to PanelWave

### Documentation

All documentation (including this README) is licensed under CC BY 4.0.

### Implementation Notice

This schema does not dictate licensing for:
- Content created using PanelWave format (your work remains yours)
- Software that reads or writes PanelWave manifests
- Player implementations (the official player is MIT-licensed)

## Support

- **Documentation**: [docs.panelwave.org](https://docs.panelwave.org)
- **Issues**: [github.com/panelwave/schema/issues](https://github.com/panelwave/schema/issues)
- **Email**: schema@panelwave.org
- **Discord**: [discord.gg/panelwave](https://discord.gg/panelwave)

---

**PanelWave Schema** - Open format for dynamic graphic novels  
Version 1.23.0 | [panelwave.org](https://panelwave.org) | Made for creators
