---DESIGN_MD_START---
## Visual Theme
Elegant, premium literary-editorial magazine aesthetic featuring a warm cream background, deep charcoal serif typography, and rich rust-orange accents. The design relies heavily on beautiful serif variable-weight text contrast, spacious layout intervals, and ultra-refined borders.

## Colors
- background: hsl(39, 48%, 92%)
- foreground: hsl(26, 27%, 10%)
- muted-foreground: hsl(29, 17%, 30%)
- border: hsla(26, 27%, 10%, 0.15)
- surface: hsl(39, 40%, 90%)
- primary: hsl(16, 73%, 35%)
- primary-foreground: hsl(39, 48%, 92%)
- primary-hover: hsl(16, 73%, 25%)
- secondary: hsl(35, 16%, 53%)
- secondary-foreground: hsl(26, 27%, 10%)
- secondary-hover: hsl(35, 16%, 43%)
- dark: hsl(26, 27%, 10%)
- dark-foreground: hsl(39, 48%, 92%)
- dark-muted: hsl(35, 16%, 53%)
- dark-border: hsla(39, 48%, 92%, 0.2)
- accent: hsl(16, 73%, 35%)

## Page Background
solid hsl(39, 48%, 92%)

## Typography
- Heading font: REQUIRED slug `fraunces` (source: "Fraunces", weights: 300, 400, 500, 600, 700)
- Body font: REQUIRED slug `fraunces` (source: "Fraunces", weights: 300, 400)
- UI/Metadata font: REQUIRED slug `instrument-sans` (source: "Instrument Sans", weights: 400, 500)
- Monospace font: REQUIRED slug `jetbrains-mono` (source: "JetBrains Mono", weights: 400)

## Components
- Accordions: Styled as full-width rectangular pill buttons (`border border-[rgba(33,25,19,0.15)] rounded-lg hover:border-[rgba(33,25,19,0.35)] transition-colors duration-200 cursor-pointer`) with internal vertical split layout.
- Cards: Thin bordered panels (`border border-[rgba(33,25,19,0.15)] bg-transparent p-6 rounded-lg`) with sharp, elegant hierarchy.
- Buttons: Rounded pill layouts (`rounded-full py-[6.72px] px-[14.4px] text-[11.52px] tracking-[0.08em] uppercase font-mono border border-[rgba(33,25,19,0.22)]`).
---DESIGN_MD_END---

## 3. Navigation Spec

- **NAV_FULL_WIDTH**: true
- **NAV_WIDTH**: 1920px (max-width: 100% with padding)
- **NAV_BACKGROUND**: hsla(39, 48%, 92%, 0.78)
- **NAV_BORDER_RADIUS**: none
- **NAV_POSITION**: sticky
- **NAV_SHADOW**: none (thin border-b border-[rgba(33,25,19,0.08)])
- **SCROLL_BEHAVIOR**: initial: hsla(39, 48%, 92%, 0.78), on scroll: hsla(39, 48%, 92%, 0.9) backdrop-filter: blur(8px)

### Layout & Elements
The navigation is a double-deck sticky header system:

1. **Top Row (Primary Header)**:
   - **Padding**: `13.6px 48px`
   - **Left**: Site title/Logo text `THE LIVING SPRING` in font-mono (`jetbrains-mono`) text-[14px] tracking-[0.15em] font-semibold text-foreground.
   - **Right**: 
     - "Open all" button: text-[11.52px], font-mono, tracking-[0.08em], color: `hsl(29, 17%, 30%)`, rounded-full, border border-[rgba(33,25,19,0.22)] px-[14.4px] py-[6.72px].
     - Theme toggle button (moon/sun icon inside a simple rounded-full container, text-[14px] color: `hsl(29, 17%, 30%)`).

2. **Bottom Row (Section Navigation Tracker / Scrollspy)**:
   - **Padding**: `8px 48px`
   - **Layout**: Flex row, centering 8 horizontal links representing each section.
   - **Links**:
     - 01 THE FULLNESS
     - 02 THE FOUNTAIN
     - 03 WHAT YOU WANT
     - 04 THE ACHE
     - 05 HOW THE HEART TURNS
     - 06 THE RIVERBED
     - 07 THE FEAST
     - 08 HONEST OBJECTIONS
   - **Link Style**:
     - fontSize: text-[11px]
     - fontWeight: font-medium
     - fontFamily: `instrument-sans`
     - textTransform: uppercase
     - Letter Spacing: tracking-[0.05em]
     - color: `hsl(29, 17%, 30%)`
     - **Active state**: Underline border color of orange-rust `hsl(16, 73%, 35%)` with active text state color `hsl(26, 27%, 10%)`. Implemented via JS ScrollSpy logic.

---

## 4. Section Plan

### Section 1: Hero (`id="hero"`)
- **Theme**: LIGHT
- **Background**: `bg-background`
- **Text**: `text-foreground`
- **Container Max-Width**: `1100px` (centered text block max-width: `736px`)
- **Padding**: Block padding `144px 96px`
- **Content**:
  - Top meta: `— A FIELD GUIDE TO FULLNESS · MMXXVI` in small text-center uppercase tracking-widest font-mono text-[11px] text-muted-foreground.
  - Heading (H1): "You were made to be **full.**"
    - Size: text-[128px] (responsive scaling down to `48px` on mobile), weight 300, leading-[1.05], serif (`fraunces`).
    - The word "full." must be rendered in rust-orange `text-accent` and in elegant italic style (`italic font-semibold`).
  - Subheading/Teaser text: "Not by managing your needs one app at a time — but by being filled, all at once, from a source that doesn't run dry."
    - Size: text-[27.2px], leading-[1.45], color: `text-foreground`, font-serif (`fraunces`).
  - Intermediate accent sentence: "There is a spring under everything you have ever wanted."
    - Color: `hsl(16, 73%, 35%)`, size: text-[16px], font-mono, tracking-[0.05em], font-medium.
  - Descriptive paragraph: "This starts with the ache you already know — the looking that never quite lands..."
    - Size: text-[18px], leading-[1.6], color: `text-muted-foreground`, max-w-[580px] mx-auto text-center.
  - Bottom meta: `SEVEN MOVEMENTS ~ 8 MIN · LONGER IF YOU OPEN IT ALL · TAP "OPEN ALL" FOR THE FULL TEXT`
    - Small font-mono, uppercase, spacing tracking-[0.1em] text-[10px] text-muted-foreground/80 mt-8.

---

### Section 2: Scripture Quote (`id="scripture-quote"`)
- **Theme**: LIGHT
- **Background**: `bg-background`
- **Text**: `text-foreground`
- **Container Max-Width**: `672px`
- **Padding**: Block padding `60.8px 60.8px`
- **Content**:
  - Divider thin horizontal line above quote.
  - Centered blockquote layout:
    - Text: "“They feast on the abundance of your house, and you give them drink from the river of your delights. For with you is the fountain of life; in your light do we see light.”"
      - Size: text-[30.4px], font-serif italic, weight 300, leading-[1.38], text-foreground.
    - Citation: `PSALM 36:8`
      - Size: text-[11px], font-mono tracking-widest text-muted-foreground uppercase mt-4.
  - Divider thin horizontal line below quote.

---

### Section 3: Movement 1 — The Fullness (`id="the-fullness"`)
- **Theme**: LIGHT
- **Background**: `bg-background` (with subtle top gradient background accent matching `linear-gradient(color(srgb 0.772549 0.282353 0.101961 / 0.0611765), rgba(0, 0, 0, 0) 70%)`)
- **Container Max-Width**: `640px`
- **Padding**: Block padding `112px 112px`
- **Content**:
  - Small category label: `— 01 . THE FULLNESS` (sans-serif uppercase tracking-widest text-[11px] text-muted-foreground)
  - Heading (H2): "🌱 Honestly? It's good news, and it's simple."
    - Size: text-[48px], font-serif (`fraunces`), weight 380, leading-[1.1]
  - Body Copy: 
    - Text: "You have real needs. You were made to be filled — by God, by people, by a place, by good work..."
    - Size: text-[21.12px], leading-[1.6], text-foreground.
  - Accordion / Dropdown section:
    - **Summary Trigger**: Rounded rectangle bordered box. Text left: `GO DEEPER — If you want the arc: It begins full, and it ends fuller`. Text right: `+` or dropdown icon.
    - **Hidden Content**: "It began whole. One garden where work and worship and body and people and meaning were a single life..."
    - Accordion styled as `border border-[rgba(33,25,19,0.15)] rounded-lg p-6 bg-transparent mt-6 hover:bg-neutral-100/20`.

---

### Section 4: Movement 2 — Tasted This (`id="tasted-this"`)
- **Theme**: LIGHT
- **Background**: `bg-background`
- **Container Max-Width**: `544px`
- **Padding**: Block padding `112px 112px`
- **Content**:
  - Small category label: `— 02 . THE TASTED`
  - Heading (H2): "🌾 You have tasted this. That's the whole argument."
    - Size: text-[48px], font-serif (`fraunces`), weight 380.
  - Body paragraphs: "A long table in a warm kitchen. The people who know your worst stories and saved you a seat anyway..."
    - Size: text-[18.88px], leading-[1.72], text-foreground.
  - Accordion Items (Multiple stacked vertically with gap-4):
    - Accordion 1:
      - Trigger Label: `GO DEEPER — The nervous system already knows the difference`
      - Expanded Content: "The good version leaves a physiological signature. A face that's genuinely glad to see you settles your whole system..."
    - Accordion 2:
      - Trigger Label: `IN SCRIPTURE — Placed in a garden, given everything at once`
      - Expanded Content: "Scripture never treats human need as embarrassing. The first humans are given — a garden, food, work, marriage..."

---

### Section 5: Movement 3 — The Fountain (`id="the-fountain"`)
- **Theme**: LIGHT
- **Background**: `bg-background`
- **Container Max-Width**: `544px`
- **Padding**: Block padding `112px 112px`
- **Content**:
  - Small category label: `— 03 . THE FOUNTAIN`
  - Heading (H2): "⛲ Every good thing is a stream. He is the source."
    - Size: text-[48px], font-serif (`fraunces`), weight 380.
  - Body paragraphs: "Here is the term the whole field guide rests on. The warm table, the steady friend, the work that mattered, the rest that actually restored..."
  - Graphic Callout Quote Box:
    - Text: "He did not come to make your life thinner. He came that you 'may have life, and have it abundantly.'"
    - Styled with prominent italic weight, centered layout, left border accent `border-l-2 border-accent pl-6 py-2`.
  - Accordion Items:
    - Accordion 1:
      - Trigger: `IN SCRIPTURE — The fountain, the bread, the vine, the light`
      - Content: "“If anyone thirsts, let him come to me and drink. Whoever believes in me…” John 7:37–38"
    - Accordion 2:
      - Trigger: `GO DEEPER — Why the source can give without emptying`
      - Content: "Everything in the attention economy runs on scarcity — your time, your money, your finite attention, divided and sold. A spring runs the other way..."

---

### Section 6: Movement 4 — What You Were Made To Want (`id="what-you-want"`)
- **Theme**: LIGHT
- **Background**: `bg-background`
- **Container Max-Width**: `768px` (Expands slightly wider for the slot grid)
- **Padding**: Block padding `112px 112px`
- **Content**:
  - Small category label: `— 04 . WHAT YOU WERE MADE TO WANT`
  - Heading (H2): "🍷 Inside you there are slots. They were the point."
    - Size: text-[48px], font-serif (`fraunces`), weight 380.
  - Intro Paragraph: "Recurring needs — connection, rest, focus, intimacy, meaning, mastery..."
    - Size: text-[18.88px] text-foreground.
  - **Slot Interactive Grid**:
    - Layout: 2-column grid (`grid grid-cols-1 md:grid-cols-2 gap-4 mt-8`)
    - Items (Interactive cards acting as custom toggles/expandables):
      - **Slot 01 Card**:
        - Title: `SLOT 01 — Connection`
        - Caption: "The need to be known by name in a room you keep coming back to."
        - Interactive Expansion: When clicked, expands inside the grid to show:
          - Heading (H5): `The real thing` (color: `rgb(154, 58, 24)`) -> content description.
          - Heading (H5): `The thin echo` (color: `rgb(154, 138, 115)`) -> content description.
          - Heading (H5): `Where it's actually found` (color: `rgb(182, 134, 47)`) -> content description.
      - **Slot 02 Card**:
        - Title: `SLOT 02 — Rest`
        - Caption: "The need for your whole system to trust that it's safe to stop."
      - **Slot 03 Card**:
        - Title: `SLOT 03 — Focus`
        - Caption: "The need for one thing to mean enough that you stay with it."
      - **Slot 04 Card**:
        - Title: `SLOT 04 — Intimacy`
        - Caption: "The need to be fully seen, and not have them leave."
      - **Slot 05 Card**:
        - Title: `SLOT 05 — Meaning`
        - Caption: "The need to pour yourself into something that would matter unwatched."
      - **Slot 06 Card**:
        - Title: `SLOT 06 — Mastery`
        - Caption: "The need to become genuinely good at something through your own hands."

---

### Section 7: Movement 5 — The Ache (`id="the-ache"`)
- **Theme**: LIGHT
- **Background**: `bg-background`
- **Container Max-Width**: `544px`
- **Padding**: Block padding `112px 112px`
- **Content**:
  - Small category label: `— 05 . THE ACHE`
  - Heading (H2): "🥀 The longing is real. So is the thing that broke."
  - Body text describing the disintegration of modern work, social separation, and hidden addictions.
  - Styled Callout block: "You are not addicted. You are *homesick* — for a fullness you've tasted and can't quite get back to alone." (Italic emphasis on homesick).
  - Accordion Items:
    - Accordion 1:
      - Trigger: `IN SCRIPTURE — The first picture of the break is hiding`
      - Content: "“And they heard the sound of the Lord God walking in the garden in the cool of the day, and the man and his wife hid themselves.” Genesis 3:8"
    - Accordion 2:
      - Trigger: `IF YOU WANT THE ANATOMY — How a thin thing keeps you coming back`
      - Content: "The mechanism is simple and worth seeing once, so you can stop blaming your willpower for it..."

---

### Section 8: Movement 6 — How the Heart Turns (`id="how-the-heart-turns"`)
- **Theme**: LIGHT
- **Background**: `bg-background`
- **Container Max-Width**: `544px`
- **Padding**: Block padding `112px 112px`
- **Content**:
  - Small category label: `— 06 . HOW THE HEART TURNS`
  - Heading (H2): "🔥 You don't fight the old love. A greater one displaces it."
  - Elegant large serif body text explaining behavioral change mechanisms and spiritual gravity.
  - Graphic text divider: `"Oh, taste and see that the Lord is good." Sight first, the turning follows the tasting.` in italic.
  - Accordion Items:
    - Accordion 1:
      - Trigger: `GO DEEPER — What the brain says about changing desire`
      - Content: "What's solid: habits live in the basal ganglia as cue–routine–reward loops..."
    - Accordion 2:
      - Trigger: `IN SCRIPTURE — Transformation by beholding, not by striving`
      - Content: "“Beholding the glory of the Lord, we are being transformed into the same image...” 2 Corinthians 3:18"

---

### Section 9: Movement 7 — The Riverbed (`id="the-riverbed"`)
- **Theme**: LIGHT
- **Background**: `bg-background`
- **Container Max-Width**: `544px`
- **Padding**: Block padding `112px 112px`
- **Content**:
  - Small category label: `— 07 . THE RIVERBED`
  - Heading (H2): "🏞️ Affection is the engine. Practice is the riverbed."
  - Practice Card Block ("START HERE THIS WEEK"):
    - Card boundary: `border border-accent rounded-lg p-8 bg-[rgba(197,72,26,0.03)]`
    - Header: `START HERE THIS WEEK` (small font-mono text-accent bold)
    - List of tasks with custom bullets or elegant custom check styles:
      - "Put the instrument on a stand..."
      - "Eat one meal with people, no screens..."
      - "Find one form of movement that requires your body to be in a room with other bodies..."
      - "Make one thing with your hands this month and give it away..."
      - "Take a real Sabbath — not an Instagram one..."
      - "Sit somewhere quiet long enough..."
  - Accordion Items:
    - Accordion 1:
      - Trigger: `GO DEEPER — Nine re-integration moves you can run inside modernity`
      - Content: "The family table, Sabbath, Walk when you can, etc."
    - Accordion 2:
      - Trigger: `THE NECESSARY WARNING — Encounter without root withers — the sower`
      - Content: "“Other seeds fell on rocky ground… and immediately they sprang up… but when the sun rose they were scorched, and since they had no root, they withered away.” Matthew 13:5–6"

---

### Section 10: Movement 8 — The Feast (`id="the-feast"`)
- **Theme**: LIGHT
- **Background**: `bg-background`
- **Container Max-Width**: `544px`
- **Padding**: Block padding `112px 112px`
- **Content**:
  - Small category label: `— 08 . THE FEAST`
  - Heading (H2): "🍞 The story doesn't end at recovery. It ends at a feast."
  - Text Content mapping the historical/theological steps (Sinai, The Shema, Incarnation, Early Church, New Jerusalem).
  - Structured lists with horizontal thin rules divider lines between stages.
  - Accordion:
    - Trigger: `IN SCRIPTURE — Come, all who thirst — and the river in the city`
    - Content: "“Come, everyone who thirsts, come to the waters...” Isaiah 55:1"

---

### Section 11: Movement 9 — Honest Objections (`id="honest-objections"`)
- **Theme**: LIGHT
- **Background**: `bg-background`
- **Container Max-Width**: `544px`
- **Padding**: Block padding `112px 112px`
- **Content**:
  - Heading (H2): "🤔 The honest objections."
  - Cards Grid for major objections:
    - **Card 1**: "This is just a clever way of selling me the same religion."
      - Tag: `FAITH - OR WHY IT, SINCE IT CAN'T BE FORCED`
      - Inner content discussing co-regulation, structure, and invitation over coercion.
    - **Card 2**: "The good experiences don't get you to God."
      - Tag: `COSMOS - AND WORTH SAYING PLAINLY`
    - **Card 3**: "You're romanticizing a past that was also brutal."
      - Tag: `HISTORY - AND PRESERVING TRUTH`
    - **Card 4**: "“Taste and see” is useless to someone who's genuinely addicted."
      - Tag: `YES - AND THIS ISN'T A SUBSTITUTE FOR HELP`
  - Style of cards: Border `border border-[rgba(33,25,19,0.15)]`, padded, with accent header colors matching tags (gold, dark muted gray, red).

---

## 5. Favicon
Generate favicon with site name "The Living Spring" using primary brand color `hsl(16, 73%, 35%)`.

---

## 6. Footer

- **Background**: `bg-transparent` (displays on main background page container)
- **Text Color**: `hsl(35, 16%, 53%)` (Muted editorial secondary text color)
- **Layout**: Centered minimal stack
- **Content**:
  - Row 1: "You were never going to fill it yourself." in standard serif text-[16px] italic.
  - Row 2: "You were made to be filled." in text-accent font-semibold italic text-[18px] mb-6.
  - Row 3: "The Living Spring · Taste → Behold → Abide · read slowly" in font-mono text-[12px] uppercase tracking-wider mb-12.
  - Bottom copyright stamp bar: `THE LIVING SPRING · A FIELD GUIDE TO FULLNESS · MMXXVI` (font-mono matching navigation bar logo text, scaled down).

---

## 7. Files

- **MODIFY**: 
  - `src/components/Navigation.astro` (Double-deck header with scrollspy and expand-all system controller)
  - `src/components/Footer.astro` (Clean literary minimal footer)
  - `src/styles/global.css` (Font faces for Fraunces, Instrument Sans, JetBrains Mono, active indicator animations, smooth details transitions)
- **CREATE**:
  - `src/components/home/Hero.astro`
  - `src/components/home/Quote.astro`
  - `src/components/home/MovementOne.astro`
  - `src/components/home/MovementTwo.astro`
  - `src/components/home/MovementThree.astro`
  - `src/components/home/MovementFour.astro` (Slots Interactive Grid)
  - `src/components/home/MovementFive.astro`
  - `src/components/home/MovementSix.astro`
  - `src/components/home/MovementSeven.astro` (Start here week block)
  - `src/components/home/MovementEight.astro`
  - `src/components/home/MovementNine.astro` (Objections Panel Grid)