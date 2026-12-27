# SEG AI: Workflow and Architecture Documentation

SEG AI is a ChatGPT-inspired AI assistant web interface built with HTML and CSS only. It presents a conversational UI with a sidebar, sample chat screens, settings, a Workflow Explorer, dark and light themes, and a responsive layout.

**Brand:** SEG · **Developer:** SEG BOSE · **Type:** AI Assistant Web Interface

> [!IMPORTANT]
> This is an **interface demo**. It has no AI model, backend, or JavaScript. All replies are pre-written samples.

**Status labels used in this document**

| Label | Meaning |
|---|---|
| ✅ **Implemented** | Works in the browser using HTML and CSS |
| 🎭 **Demo** | Visible, but static or without the behavior it suggests |
| 🔜 **Planned** | Not present in the source; a future opportunity |

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Project Objectives](#2-project-objectives)
3. [Application Features](#3-application-features)
4. [Technology Stack](#4-technology-stack)
5. [Project Architecture](#5-project-architecture)
6. [HTML Structure](#6-html-structure)
7. [CSS Architecture](#7-css-architecture)
8. [Design System and Theme Management](#8-design-system-and-theme-management)
9. [UI Component Breakdown](#9-ui-component-breakdown)
10. [Navigation Workflow](#10-navigation-workflow)
11. [Chat Interface Workflow](#11-chat-interface-workflow)
12. [Message Presentation Workflow](#12-message-presentation-workflow)
13. [Attachment and File Preview Workflow](#13-attachment-and-file-preview-workflow)
14. [Voice Interface Workflow](#14-voice-interface-workflow)
15. [Workflow Explorer](#15-workflow-explorer)
16. [Responsive Design Workflow](#16-responsive-design-workflow)
17. [Accessibility and User Experience](#17-accessibility-and-user-experience)
18. [Development and Maintenance Workflow](#18-development-and-maintenance-workflow)
19. [Testing and Quality Assurance](#19-testing-and-quality-assurance)
20. [Performance Optimization](#20-performance-optimization)
21. [Future Development Roadmap](#21-future-development-roadmap)

## 1. Project Overview

SEG AI is a single HTML document with one stylesheet. Every view is a `<section class="screen">` inside that document. Links change the URL fragment (for example `#code`), and CSS shows the matching section.

State is handled by native HTML controls:

| State | Mechanism |
|---|---|
| Current screen | URL fragment and `:target` |
| Theme | Radio buttons and `:has()` |
| Sidebar open or collapsed | Checkbox `#menu` |
| Attachment menu | `<details>` / `<summary>` |
| Settings and Workflow tabs | Radio buttons |

## 2. Project Objectives

The objectives below describe what the source code delivers.

- Present a modern, ChatGPT-inspired conversational interface.
- Provide navigation and view switching without JavaScript.
- Demonstrate common assistant scenarios: text, code, image, document, web search, data, and image creation.
- Offer dark and light themes from one set of CSS variables.
- Adapt the layout to narrow screens.
- Explain an AI assistant's conceptual pipeline through the Workflow Explorer.

## 3. Application Features

| Feature | Status | Notes |
|---|---|---|
| Screen navigation | ✅ Implemented | Fragment links, 16 screens |
| Dark and light themes | ✅ Implemented | Dark by default; choice is not saved |
| Sidebar toggle | ✅ Implemented | Collapses on desktop, slides in on mobile |
| Settings and Workflow tabs | ✅ Implemented | CSS-only panels |
| Attachment menu | ✅ Implemented | Opens a menu of links to demo screens |
| Responsive layout | ✅ Implemented | One breakpoint at 760px |
| Reduced motion | ✅ Implemented | Disables animations and transitions |
| Chat history | 🎭 Demo | Five fixed entries |
| Search Chats | 🎭 Demo | Input accepts text but does not filter |
| Message composer and Send | 🎭 Demo | Text can be typed but not sent |
| Copy, Copy code, Regenerate | 🎭 Demo | Buttons have no behavior |
| File and image upload | 🎭 Demo | No file input; links open samples |
| Web search, data analysis, image creation | 🎭 Demo | Pre-written results and CSS artwork |
| Voice mode | 🎭 Demo | Animation only; microphone is not used |
| Language selector | 🎭 Demo | Text stays in English |
| Privacy checkboxes | 🎭 Demo | Nothing is stored |
| Explore GPTs, Projects, Library | 🎭 Demo | Static cards that link to samples |
| Profile | 🎭 Demo | Static text; no authentication |

## 4. Technology Stack

| Layer | Technology | Use |
|---|---|---|
| Markup | HTML5 | Structure, native controls, ARIA labels |
| Styling | CSS3 | Layout, themes, state, animation |
| Layout | Flexbox, CSS Grid | App shell, threads, card grids |
| Selectors | `:has()`, `:target`, `:checked`, `~` | State and view switching |
| Typography | System font stacks | No web fonts |
| Icons | Unicode symbols and emoji | No icon library |
| Graphics | CSS gradients | Orb, artwork, voice visual |

There is no JavaScript, framework, package manager, build step, or external asset. To view the project, open `index.html` in a modern browser.

## 5. Project Architecture

```text
project-root/
├── index.html    # Structure, screens, sample content
├── style.css     # Tokens, layout, components, state logic
└── WORKFLOW.md   # This document
```

```mermaid
flowchart TD
    A[User interaction] --> B{Control type}
    B -->|Fragment link| C[":target shows a screen"]
    B -->|Theme radio| D[":has() overrides CSS variables"]
    B -->|Menu checkbox| E["Sibling selector moves the sidebar"]
    B -->|Tab radio| F["Sibling selector shows a panel"]
    B -->|details summary| G[Native attachment menu]
```

## 6. HTML Structure

```text
body
├── input#dark, input#light        theme radios (.hide)
├── input#menu                     sidebar checkbox (.hide)
└── div.app
    ├── aside                      sidebar
    ├── label.shade                mobile backdrop
    └── main
        ├── header
        ├── div.stage              16 section.screen elements
        ├── div.composer
        └── p.note                 demo disclaimer
```

| Screen group | IDs |
|---|---|
| Home | `home` |
| Chat samples | `general`, `code`, `image`, `docs`, `tech`, `search`, `data`, `create` |
| Voice | `voice` |
| Pages | `gpts`, `projects`, `library`, `history`, `settings`, `workflow` |

> [!WARNING]
> Source order matters. The theme and menu inputs must stay **before** `.app`, and `#home` must stay the **last** section in `.stage`. The sibling selector `~` depends on both.

## 7. CSS Architecture

`style.css` is organized in this order:

| Order | Area | Key selectors |
|---|---|---|
| 1 | Tokens and themes | `:root`, `:root:has(#light:checked)` |
| 2 | Reset and base | `*`, `body`, `.hide`, `:focus-visible`, `.app` |
| 3 | Sidebar | `aside`, `.brand`, `.foot`, `.avatar` |
| 4 | Header | `header`, `.pill`, `.icon` |
| 5 | Screens and routing | `.stage`, `.screen`, `#home` |
| 6 | Visual elements | `.orb`, `.voice`, `.chips` |
| 7 | Conversation | `.thread`, `.me`, `.ai`, `figure`, `.art`, `.bars` |
| 8 | Pages and controls | `.grid`, `.row`, `.tabs`, `.panel` |
| 9 | Composer | `.composer`, `details`, `.send`, `.note` |
| 10 | Media queries | `max-width: 760px`, `prefers-reduced-motion` |

The core routing rules:

```css
.screen{display:none}
.screen:target{display:block}
#home{display:flex}
.screen:target~#home{display:none}
```

Home is visible by default and hides when an earlier screen is targeted. A later rule gives `.center:target` (the voice screen) a centered flex layout.

The composer and disclaimer are hidden on page and voice screens:

```css
main:has(.page:target,#voice:target) :is(.composer,.note){display:none}
```

## 8. Design System and Theme Management

### Color tokens

| Variable | Role | Dark (default) | Light |
|---|---|---|---|
| `--bg` | Main background | `#212121` | `#fff` |
| `--side` | Sidebar, menu, inline code surface | `#171717` | `#f7f7f8` |
| `--soft` | Bubbles, hover, inputs, composer | `#303030` | `#efeff1` |
| `--text` | Primary text | `#ececec` | `#18181b` |
| `--muted` | Secondary text | `#a8a8a8` | `#62626b` |
| `--line` | Borders | `#414141` | `#dedee3` |
| `--accent` | Primary accent | `#8b7cff` | `#5b46e0` |

`color-scheme` is set to `dark` or `light` to match. `--h` is a separate, per-element variable that sets chart bar height.

**Fixed colors (same in both themes):** code figure `#0d0d12` with `#eee` text, caption `#2a2a33`, code keywords `#b3a8ff`, orb and voice gradients (`#d9d2ff`, `#2bb8c4`), pulse glow `#8b7cff88`, mobile backdrop `#0008`, and the artwork gradients.

### Typography

| Element | Value |
|---|---|
| Body | `15px/1.6 ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif` |
| Code | `ui-monospace, Consolas, monospace` at `.92em` |
| `h1` | `clamp(24px, 3.5vw, 34px)`, line-height `1.25`, letter-spacing `-.02em` |
| Brand | `18px`, weight `700` |
| Disclaimer | `12px` |

### Spacing and layout

There is no spacing token scale; values are written directly in rules.

| Item | Value |
|---|---|
| Sidebar width | `260px` |
| Content and composer maximum width | `740px` |
| Screen padding | `20px` |
| Conversation gap | `24px` |
| AI response gap | `10px` |
| Card grid | `repeat(auto-fill, minmax(180px, 1fr))`, gap `12px` |

### Border radii

| Radius | Used on |
|---|---|
| `5px`–`10px` | Inline code, buttons, nav links, icons, file chips, inputs |
| `12px` | Chips, artwork, code figure, attachment menu |
| `14px` | Grid cards |
| `20px` | User bubble, pills, tab labels |
| `28px` | Composer |
| `50%` | Avatar, orb, voice visual, Send and attach buttons |

### Interaction states and motion

| State or effect | Behavior |
|---|---|
| Hover: links, icons, rows | `--soft` background |
| Hover: chip links and grid cards | Accent border, lift of `2px` over `.2s` |
| Focus | `2px` solid accent outline, `2px` offset |
| Selected tab | Accent background, white text |
| Screen and panel entry | `in` keyframes: fade and `6px` rise over `.3s` |
| Voice visual | `pulse` keyframes: scale and glow, `2.4s`, infinite |
| Sidebar | `margin` and `transform` transitions, `.25s` |

Breakpoint and reduced-motion rules are covered in sections [16](#16-responsive-design-workflow) and [17](#17-accessibility-and-user-experience).

### Theme workflow

```mermaid
flowchart LR
    A["Theme control<br/>header ☀/☾ or Settings"] --> B["Radio #light or #dark checked"]
    B --> C[":root:has(#light:checked)<br/>matches or not"]
    C --> D[CSS variables update]
    D --> E[Interface appearance changes]
```

The header shows only the control for the other theme. The theme is not saved by the application and does not follow the operating system preference.

## 9. UI Component Breakdown

| Component | Structure | Purpose | Status |
|---|---|---|---|
| Sidebar | `aside` | Brand, navigation, recent chats, settings, user | ✅ Navigation |
| Header | `main > header` | Menu toggle, title, voice link, theme controls | ✅ |
| Main application area | `main` > `.stage` | Holds screens, composer, note | ✅ |
| Chat screen | `section.screen` | One sample scenario | 🎭 |
| Conversation thread | `.thread` | Centered column of messages | ✅ Layout |
| User message | `.me` | Right-aligned bubble, maximum 85% width | 🎭 |
| AI response | `.ai` | Text, lists, quotes, media, actions | 🎭 |
| Code figure | `figure` > `figcaption` + `pre` | Code with language label and copy button | 🎭 |
| File preview | `.file` | Bordered filename chip | 🎭 |
| Search result | `#search` `.ai` with `.chips` | Demo badge, answer, source labels | 🎭 |
| Chart demonstration | `.bars > i` | Four-month CSS bar chart | 🎭 |
| Voice interface | `#voice` | Animated circle, status text, End link | 🎭 |
| Chat composer | `.composer` | Attach menu, textarea, voice link, Send | 🎭 |
| Settings panel | `#settings .tabs` | Profile, Appearance, Language, Privacy | ✅ Tabs, 🎭 settings |
| Workflow Explorer | `#workflow .tabs` | Seven explanatory steps | ✅ Tabs |

```mermaid
flowchart TD
    App[".app"] --> Side[Sidebar]
    App --> Main[main]
    Main --> Head[Header]
    Main --> Stage[".stage"]
    Main --> Comp[Composer]
    Stage --> Chat[Chat screens]
    Stage --> Pages[Page screens]
    Stage --> Voice[Voice screen]
    Chat --> Thread[".thread"]
    Thread --> Me[".me"]
    Thread --> AI[".ai"]
```

## 10. Navigation Workflow

```mermaid
flowchart LR
    S[Sidebar] --> N["New chat → #home"]
    S --> H["Search chats → #history"]
    S --> G["Explore GPTs → #gpts"]
    S --> P["Projects → #projects"]
    S --> L["Library → #library"]
    S --> W["Workflow explorer → #workflow"]
    S --> R["Recent chats → sample screens"]
    S --> T["Settings and user → #settings"]
```

| Source | Destinations |
|---|---|
| Brand and New chat | `#home` |
| Recent | `#general`, `#code`, `#image`, `#docs`, `#tech` |
| Explore GPTs | Code Mentor `#code`, Data Analyst `#data`, Image Studio `#create`, Researcher `#search` |
| Projects | Exam prep `#general`, Python practice `#code`, Reports `#docs` |
| Library | Sunrise hills `#create`, `quarterly-report.pdf` `#docs`, `sales.csv` `#data` |
| Home chips | The same five screens as Recent |

Because each screen has its own fragment, direct links and browser Back and Forward work. "New chat" returns to the home screen; it does not create a conversation.

## 11. Chat Interface Workflow

The intended user journey is shown below. Dashed arrows are **not connected** in the current source.

```mermaid
flowchart LR
    A[User input] --> B[Message composer]
    B -. not implemented .-> C[Conversation interface]
    C --> D["AI response display<br/>(pre-written sample)"]
    D -. no behavior .-> E[Copy / Regenerate]
```

What works today:

1. The user opens a sample through a sidebar link, home chip, card, or attachment menu item.
2. The screen shows a fixed user message and a fixed response.
3. The user can type in the composer, but typed text is never added to the thread.

The composer's textarea uses `field-sizing: content` with a `120px` maximum height. Browsers without that property keep the initial height.

## 12. Message Presentation Workflow

`.thread` stacks messages in a grid. `.me` aligns to the right; `.ai` fills the column without a bubble.

```html
<div class="thread">
    <p class="me">Explain how HTTPS works.</p>
    <div class="ai">
        <p>...</p>
        <div class="acts"><button>⧉ Copy</button><button>↻ Regenerate</button></div>
    </div>
</div>
```

| Screen | Response elements | Copy / Regenerate shown |
|---|---|---|
| `general` | Heading, ordered list, blockquote | Yes |
| `code` | Inline code, code figure | Yes, plus Copy code |
| `image` | Unordered list | Yes |
| `docs` | Heading, unordered list | Yes |
| `tech` | Paragraph, ordered list | Yes |
| `search` | Demo badge, paragraph, source chips | No |
| `data` | Paragraph, bar chart | No |
| `create` | Large CSS artwork, caption | No |

Code keywords are colored by hand with `<em>`; there is no syntax highlighter. Source chips are text labels, not links.

## 13. Attachment and File Preview Workflow

```mermaid
flowchart LR
    A["Attachment selection<br/>＋ menu"] --> B[Fragment link]
    B --> C["Sample file or image preview"]
    C --> D[Conversation display]
```

No file is selected, read, or uploaded.

| Menu item | Screen | Preview shown |
|---|---|---|
| Upload image | `#image` | CSS landscape (`.art`) |
| Upload file | `#docs` | `.file` chip: `quarterly-report.pdf, 12 pages` |
| Web search | `#search` | `.file` badge: Web search (demo) |
| Data analysis | `#data` | `.file` chip: `sales.csv`, bar chart |
| Code help | `#code` | Code figure |
| Create image | `#create` | Large CSS artwork (`.art.big`) |

The `<details>` menu stays open after an item is selected. Select **＋** again to close it.

## 14. Voice Interface Workflow

```mermaid
flowchart LR
    A["Entry: header Voice or composer 🎙"] --> B["#voice screen"]
    B --> C["Status: microphone is not active"]
    C --> D["✕ End → #home"]
```

The screen shows a pulsing circle, the title "Voice mode preview", and a status line. The composer and disclaimer are hidden. No audio is requested, recorded, or played.

## 15. Workflow Explorer

The Workflow Explorer (`#workflow`) is an educational view of how an AI assistant generally works. It **does not describe processing performed by this project**.

| Step | Panel | Summary |
|---|---|---|
| 1 | User input | Type, speak, or attach a file |
| 2 | Input processing | Convert speech and files into model-readable form |
| 3 | Context preparation | Combine instructions, history, and file content |
| 4 | AI model | Read the context and decide how to answer |
| 5 | Tool processing | Run search or code when needed |
| 6 | Response generation | Write the answer piece by piece |
| 7 | Display response | Format text, code, and images |

Radios `w1`–`w7` select panels using `:nth-of-type`. The CSS supports **up to seven tabs**. An eighth tab needs another selector in the `.tabs>input:nth-of-type(n):checked~.panel:nth-of-type(n)` rule.

## 16. Responsive Design Workflow

| Behavior | Above 760px | 760px and below |
|---|---|---|
| Sidebar default | Visible, in the layout | Off-screen |
| `#menu` checked | Sidebar collapses (`margin-left: -260px`) | Sidebar slides in |
| Backdrop | Hidden | Shown while sidebar is open |

Fluid techniques used at all widths:

- `100dvh` with a `100vh` fallback for app height.
- `clamp()` for the home heading.
- `auto-fill` / `minmax()` card grids.
- `min(740px, 100% - 24px)` composer width.
- Wrapping chips and tabs, and horizontal scrolling for code.

On mobile, the drawer **stays open after a sidebar link is selected**. Tap the backdrop to close it.

## 17. Accessibility and User Experience

### Implemented

- `lang="en"` and a viewport meta tag.
- Landmarks: `aside`, `main`, `header`, `nav`.
- `aria-label` on several icon controls, the textarea, search field, and main artwork.
- Visible focus outline, including for tab radios.
- Reduced-motion support:

```css
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
```

### Known limitations

| Issue | Effect | Suggested fix |
|---|---|---|
| Theme and menu inputs are invisible | Keyboard focus on them cannot be seen | Style the matching labels on focus |
| Off-screen sidebar links remain focusable | Focus can move to hidden content | Add `visibility: hidden` to the closed state |
| White on dark-theme accent `#8b7cff` is about 3.3:1 | Below WCAG AA 4.5:1 for normal text | Darken the accent used behind text |
| Demo buttons look active | Users may expect a response | Mark as disabled or explain visually |
| No current-page indicator in the sidebar | Location is less clear | Add an active style |
| Only the home screen has an `h1` | Weaker heading navigation | Add a heading to each screen |
| Chart has no detailed text alternative | Values are not available to screen readers | Add labeled values or a table |

No formal accessibility audit or screen reader test is recorded.

## 18. Development and Maintenance Workflow

```mermaid
flowchart LR
    A[Planning] --> B[HTML structure] --> C[CSS design system] --> D[Component styling] --> E[Responsive design] --> F[Accessibility] --> G[Testing] --> H[Optimization] --> I[Deployment]
    G -. defects .-> D
```

| Stage | Activity |
|---|---|
| Planning | Define the screen, its entry points, and whether it is functional or a demo |
| HTML structure | Add semantic markup with a unique ID |
| CSS design system | Reuse existing tokens before adding new ones |
| Component styling | Reuse `.thread`, `.grid`, `.tabs`, `.pill` |
| Responsive design | Check both sides of 760px |
| Accessibility | Check labels, keyboard order, focus, contrast |
| Testing | Run the checklist in [section 19](#19-testing-and-quality-assurance) |
| Optimization | Remove unused rules and duplication |
| Deployment | Publish both files together on any static file host |

### Adding a screen

Insert the section inside `.stage`, **before** `#home`:

```html
<section id="new-screen" class="screen page">
    <h2>New screen</h2>
</section>
```

Then add a link with `href="#new-screen"`. Use the `page` class to hide the composer, or omit it for a chat screen.

### Safe modification rules

- Keep the input, `.app`, and `#home` order described in [section 6](#6-html-structure).
- Do not rename `#dark`, `#light`, `#menu`, or `#home` without updating the CSS.
- Define any new color token in **both** `:root` blocks.
- Keep the sidebar width and the `-260px` collapse value equal.
- Keep tab inputs, labels, and panels as siblings inside `.tabs`.
- Use unique radio `name` values for each tab group.
- Update this document when behavior or tokens change.

## 19. Testing and Quality Assurance

The project includes no automated test suite. Use this manual checklist:

- [ ] Every fragment link opens the expected screen.
- [ ] Home appears with no fragment and with `#home`.
- [ ] Back and Forward restore the previous screen.
- [ ] Both themes are readable on every screen.
- [ ] Theme controls work in the header and in Settings.
- [ ] Sidebar opens and closes above and below 760px.
- [ ] All settings tabs and Workflow Explorer steps work.
- [ ] Attachment menu opens, links work, and it closes.
- [ ] Composer is hidden on page and voice screens.
- [ ] No horizontal page scrolling at narrow widths.
- [ ] Keyboard navigation and focus are usable.
- [ ] Reduced-motion setting stops animation.
- [ ] Layout works in current Chrome, Edge, Firefox, and Safari.
- [ ] HTML and CSS are checked with validators.

`:has()` is essential for theme switching and composer hiding, so test the oldest browser version you intend to support.

## 20. Performance Optimization

**Current strengths**

- Two local files with no scripts, fonts, images, or third-party requests.
- Graphics are drawn with CSS.
- Screen switching needs no network requests.

**Possible improvements**

- Minify HTML and CSS for production if file size becomes a concern.
- All screens load in one document; split or render them on demand if content grows.
- The voice glow animates `box-shadow`, which causes repainting. Animating opacity on a separate glow layer is usually cheaper.
- Measure before optimizing. No performance measurements are recorded for this project.

## 21. Future Development Roadmap

Everything here is 🔜 **Planned** and would require work beyond the current source.

**Interface fixes**

- [ ] Change the composer placeholder from "Message Nova" to match the SEG AI brand.
- [ ] Align the avatar initials (sidebar shows "A", Settings shows "B") and the display name ("SEG BOSE" and "Bose").
- [ ] Close the mobile drawer and attachment menu after selection.
- [ ] Resolve the limitations in [section 17](#17-accessibility-and-user-experience).
- [ ] Remove or replace personal contact details before public release.

**Functionality**

- [ ] Sending and rendering messages.
- [ ] Copy and Regenerate actions.
- [ ] Real chat history and search.
- [ ] Theme and settings persistence.
- [ ] File and image selection with previews.
- [ ] Voice input with microphone permission handling.
- [ ] Interface translation for the listed languages.

**Services**

- [ ] AI model integration through a secure server-side layer.
- [ ] Web search, data analysis, and image generation.
- [ ] Accounts, authentication, and data storage with clear privacy controls.
