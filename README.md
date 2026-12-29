# 🪷 देवनागरी Verlet Odyssey (`devanagari-verlet-odyssey`)

> **⏸️ PAUSED — STEPPING BACK TO PAPER (`v0.1.0-alpha` Scaffolding)**  
> *Active coding is intentionally paused while the maintainer practices **actual on-paper Devanagari calligraphy** and conducts independent epistemic research before populating the repository.*  
>
> **Why the pause?** Using LLM assistance to scaffold cultural documentation introduces constant ethical forks—silently erasing native orthography while defaulting to a 19th-century philological voice that treats every user like a linguistics professor on a pseudo-colonial adventure. The core point of this project is tactile, contemplative creative coding and embodied craft, not academic semantics. Once grounded in physical brushwork on real paper, development will resume on the planned zero-float `Q16.16` Verlet ribbon physics, Celestial Brush stroke recognition, `WCAG-AAA` Washi/Slate modes, and `<= 780 Hz` WebAudio soundscape.### 🌍 Beyond a Single Print Default: Multi-Script Horizons
### 🔗 Further Reading & Open-Source Script Tools

* **Learn Sanskrit & Devanagari:** [`Borealiscodes/awesome-sanskrit-fork`](https://github.com/Borealiscodes/awesome-sanskrit-fork) — Screen-reader-accessible, script-tagged fork of [`codefordharma/awesome-sanskrit`](https://github.com/codefordharma/awesome-sanskrit) (`संस्कृतम्`), featuring grammar guides (including [learnsanskrit.org](https://www.learnsanskrit.org/guide/)), dictionaries, and FOSS tools. *(Note: Maintained as an active fork because the upstream list has been dormant for ~3 years and several legacy links—including `holybooks.com`, which now redirects to online casino pages—became an unintended lesson in impermanence (`अनित्य` / *anitya*) and required replacement with verified public-domain mirrors.)*
* **Primary Texts & Corpora:** [`epicfaace/awesome-sanskrit`](https://github.com/epicfaace/awesome-sanskrit) — Directory of digitized Sanskrit texts, critical editions, and morphological lexicons.
* **Explore South Asian Scripts:** [`virtualvinodh/aksharamukha`](https://github.com/virtualvinodh/aksharamukha) — Open-source converter across 120+ South Asian/Brahmic scripts and scholarly transliteration standards (IAST, ISO-15919, SLP1), also live at [aksharamukha.com](https://www.aksharamukha.com/).
* **Programmatic Transliteration:** [`indic-transliteration/sanscript.js`](https://github.com) — Actively maintained library for lossless conversion between Devanagari, regional scripts, and IAST.

While this prototype begins with **Devanagari** (देवनागरी)—the modern print standard for Sanskrit—Sanskrit itself was historically written across diverse regional scripts throughout South Asia, including **Śāradā** (Kashmir), **Grantha** and **Malayalam** (South India), **Bengali–Assamese**, **Telugu**, and **Kannada**.

Because our architecture stores characters as **explicit `Q16.16` stroke paths** rather than relying on pre-installed system fonts, the same Verlet ribbon and stroke-recognition engine can eventually expand to support additional South Asian scripts—treating every writing system as a first-class geometric citizen rather than an optional font pack.


**A zero-dependency, zero-float (`FP_OPS = 0`) cosmic traversal and Celestial Brush calligraphy studio for learning to trace Devanagari script—uniting the 14-segment Verlet ribbon physics of [`Cosmic-Ballet-Traversal`](https://github.com), the multi-stroke gesture & `<= 780 Hz` folk engine of [`Zen-Shodo-Koan-Brush-Sanctuary`](https://github.com), and the velocity-tapered bristle & *washi* craft of [`Okami-Shodo-Enso-Canvas`](https://github.com).**

---

## 🌱 Why This Repository Exists

This project was born out of two real-world moments of **digital script erasure** while building contemplative, offline-first creative tools:

1. **The "Tofu Box" (`U+0936`) in Continuous Integration:**  
   When rendering a `460×460` Sanskrit mandala avatar (`starlight-navarasa`) on a standard Ubuntu CI runner, the geometric lotus rendered cleanly—while the Sanskrit labels collapsed into rows of rectangular boxes containing hex digits (`0936 0943 0919...`), known in typography as **"tofu."** Because the container defaulted to `fonts-noto-core` instead of `fonts-noto-extra`, the system had no glyphs for Devanagari and printed raw Unicode addresses instead.
2. **LLM Refactoring Attrition:**  
   When asking a large language model to condense a Markdown profile section containing the nine *Rasas* (*Navarasa* / नवरस), the model restructured the table into a compact list and **silently deleted every Devanagari character** (`शान्त`, `शृङ्गार`, `वीर`), leaving behind only Western Latin transliterations (*Śānta*, *Śṛṅgāra*, *Vīra*).

If neither default Linux font stacks nor commercial LLMs can be trusted to preserve non-Latin scripts without explicit intervention, **we have to encode the script's geometry directly into our tools**. Instead of relying on fragile system fonts or multiple-choice flashcards, this studio turns Devanagari characters into **tactile, zero-float constellations** that you trace with a responsive Celestial Brush—crowned by the binding horizontal headline bar (**शिरोरेखा / *śirorekhā***)—to unlock harmonic gates across calm *washi* parchment or a twilight sky.

---

## 📜 Language vs. Script vs. Transliteration: Sanskrit, Devanagari & Latin IAST

A common blind spot in software design—and AI summarization—is treating **Sanskrit**, **Devanagari**, and **Latin IAST** as interchangeable encodings of the same text. In reality, they represent three distinct linguistic and cultural layers:

| Layer | What It Is | Example (*Peace / Stillness*) | What Gets Lost When Substituted |
| :--- | :--- | :--- | :--- |
| **Sanskrit** (*Saṃskṛtam* / संस्कृतम्) | **The Classical Language** — A classical South Asian language rooted in a living oral and literary tradition, governed by precise articulatory phonetics (*Śikṣā*) and deep philosophical nuance. | Spoken realization: `/ɕɑːn.t̪ɐ/` | Oral cadence, metered prosody, and semantic depth are flattened when treated as plain string tokens. |
| **Devanagari** (देवनागरी) | **The Primary Abugida Script** — A South Asian syllabic writing system in which consonants carry an inherent vowel (`a`), vowel signs (*mātrās*) orbit consonant stems, clusters fuse into conjunct ligatures (*saṃyuktākṣara*), and syllables suspend from a continuous top line (*śirorekhā*). | **शान्त** (`श` + `ा` + `न्` + `त`) | Spatial architecture, conjunct topology, scribal aesthetics, and living South Asian orthographic heritage vanish when collapsed into ASCII or Latin characters. |
| **Latin IAST** (*International Alphabet of Sanskrit Transliteration*) | **A Scholarly Romanization Standard** — A 19th- and 20th-century diacritical mapping (`ā`, `ṛ`, `ṅ`, `ś`, `ṣ`) created for cross-linguistic indexing and academic reference across non-Indic publishing systems. | ***Śānta*** | Useful as a cross-script reference key, **never a substitute** for native orthography. Treating IAST as "equivalent" erases a primary script in favor of a colonial-era typographic compromise. |


---

## ⚙️ How LLMs and Software "Defaults" Quietly Choose What to Preserve

Erasure in modern computing rarely looks like an explicit ban. Instead, it happens through **silent defaults** baked into infrastructure and AI training pipelines:

* **Subword Tokenizer Economics (LLM Bias):** Commercial LLMs are trained predominantly on English and Latin-script data. In subword tokenizers, common English words or precomposed Latin characters take `1` token, whereas Devanagari consonant clusters and vowel *mātrās* (`शृङ्गार`) fragment into `4–8` tokens. When an LLM is asked to "summarize," "clean up," or "make concise," its optimization pressure treats high-token non-Latin scripts as expendable clutter while preserving low-token Latin approximations.
* **Minimalist Container Defaults (`fonts-noto-core`):** Cloud runners and mobile OS images ship with Basic Latin fonts preinstalled while treating South Asian, Southeast Asian, and Indigenous scripts as "extra" packages (`fonts-noto-extra`). Latin renders by default; everything else fails silently into tofu (`□`).
* **Static Text vs. Embodied Geometry:** Even when a font *does* load, a static glyph hides how a character is built—where the brush enters, how the vertical spine (*daṇḍa*) anchors the syllable, and how the *śirorekhā* seals the word last.

---

## 🖌 Celestial Brush Engine That Actually Works (`Q16.16` Fixed-Point)

Drawing inspiration from *Ōkami*’s Celestial Brush and our `Okami-Shodo-Enso-Canvas` kernel, freehand calligraphy in a browser often fails because raw pointer events are jittery, corners over-smooth, and multi-stroke characters break under arbitrary timeouts. Our **Celestial Brush Engine** solves this in deterministic `Q16.16` integer math (`1.0 === 65,536`):

1. **Dual-Coupled Verlet Nib (Tremor-Free Precision):**  
   A 14-segment damped Verlet chain smooths high-frequency touch jitter while preserving sharp calligraphic corners (*koṇa*) at the base of vertical *daṇḍa* stems.
2. **Inverse-Velocity Bristle Tapering & *Kasure* Filaments:**  
   Slow, deliberate strokes widen the nib (`18.5 px`) as ink pools into the paper grain; swift sweeps taper down (`2.4 px`) with multi-bristle dry-brush *kasure* streaks—giving immediate physical feedback on stroke rhythm without floating-point drift.
3. **Topological Stroke-Segment Matching (No Pixel-Tracing Jail):**  
   Rather than forcing rigid pixel-by-pixel tracing, the Celestial Brush classifies strokes by **directional winding, start/end anchor topology, and curvature invariants** (`VAKRA` bowl, `DANDA` vertical spine, `MATRA` hook, and `SHIROREKHA` top bar). Forgiving spatial tolerances (`±18%` bounding scale) let natural handwriting succeed reliably on both mobile touchscreens and desktop mice.
4. **Pause-Tolerant *Śirorekhā* Binding & Loop Guards:**  
   Multi-stroke *akṣaras* wait patiently (zero countdown timer) until you sweep the crowning horizontal *śirorekhā* left-to-right across the top—while gently deflecting unbroken headlines away from protected upper loops in **ध** (*dha*), **भ** (*bha*), and **श** (*śa*).
5. **Celestial Miracle Bloom:**  
   Sealing an *akṣara* with its *śirorekhā* triggers a calm, non-strobing Celestial Brush resonance: floating golden/indigo *sakura*-lotus petals drift along the completed glyph while a `<= 780 Hz` *Koto* + *Bonshō* pentatonic chord resolves to *Śānta*.

---

## 📄 WCAG-AAA Compliant *Washi* Mode & Dual-Surface Accessibility

Traditional digital "parchment" themes often fail low-vision users by pairing low-contrast beige backgrounds with washed-out sepia ink. Both surface modes in `devanagari-verlet-odyssey` are engineered to meet strict **WCAG-AAA (`>= 7.0:1` contrast ratio)** standards across UI text, constellation guide nodes, and mineral ink pigments:

| Surface Mode | Background Hex | Primary Ink / Text | Contrast Ratio | Guide Constellation & Accent | Sensory & Accessibility Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Daylight *Washi* Mode** (Default Parchment) | `#F7F3E8` (Warm Unbleached *Kōzo* Washi) | `#141210` (Deep *Sumi* Pine-Soot Black) | **16.8 : 1** (`WCAG-AAA`) | `#7C2D12` (Deep Vermilion *Shu* — **9.4 : 1**) & `#1E3A8A` (Awa Indigo — **9.8 : 1**) | Tactile daytime calligraphy studio with subtle procedural fiber texture (`<= 3%` luminance variance so ink contrast never dips below `7:1`). |
| **Twilight Slate Mode** (Low-Glare Nocturnal) | `#0A0E17` (Midnight Slate) | `#F8FAFC` (*Śānta* White-Silver) | **18.4 : 1** (`WCAG-AAA`) | `#FCD34D` (*Vīra* Resolve Gold — **13.2 : 1**) & `#BAE6FD` (*Adbhuta* Sky — **14.6 : 1**) | High-contrast dark sanctuary for photophobic, migraine-prone, and late-night learners. |

* **WCAG-AAA Pigment Lock:** Every selectable mineral pigment (*Sumi* Black, Deep Vermilion *Shu*, Awa Indigo, Malachite Forest, Imperial Violet) is automatically paired with a luminance-verified stroke halo so ink never blends into either `#F7F3E8` *Washi* or `#0A0E17` Slate.
* **Zero-Strobe & `prefers-reduced-motion`:** Celestial blooms cap frame-to-frame luminance delta at `< 5%` and settle immediately into static high-contrast ink when reduced motion is enabled.
* **1:1 Keyboard & Screen-Reader Parity:** Every stroke primitive (`C` curve, `|` stem, `M` *mātrā*, `-` *śirorekhā*) has high-contrast `WCAG-AAA` tactile buttons, `aria-live="polite"` announcements, and a 5-cell Unicode Braille bar (`U+2800–U+28FF`).

---

## 📁 Planned Repository Scaffolding

```text
devanagari-verlet-odyssey/
├── index.html                        # Washi/Slate viewport, Celestial Brush controls & WCAG-AAA HUD
├── style.css                         # WCAG-AAA Washi (#F7F3E8) & Midnight Slate (#0A0E17) themes
├── package.json                      # Zero-dependency ESM manifest (npm test -> node --test)
├── LICENSE                           # MIT License
├── README.md                         # Origin story, Sanskrit/Devanagari/IAST guide & Celestial Brush spec
├── manifests/
│   └── navarasa_aksharas.jsonl       # 1:1 locked Devanagari, IAST, Q16.16 stroke paths & FNV-1a audio hashes
├── src/
│   ├── core-q16.js                   # Signed Q16.16 fixed-point math & lookup-table trigonometry (FP_OPS = 0)
│   ├── celestial-brush.js            # 14-segment Verlet nib, inverse-speed bristle taper & kasure filaments
│   ├── akshara-classifier.js         # DANDA, VAKRA, MATRA & SHIROREKHA topological matcher & loop guard
│   ├── washi-renderer.js             # WCAG-AAA Washi & Slate surfaces, mineral pigments & Celestial blooms
│   ├── devanagari-soundscape.js      # Mute-by-default <= 780 Hz D-E-G-A-B folk ensemble & spatial pitch glide
│   └── app.js                        # 60 Hz fixed-timestep loop, pointer/keyboard parity & SHA-256 receipt
├── audio/
│   └── cues/                         # Content-hashed (FNV-1a) <= 780 Hz en_GB-alan-medium phonetic WAV clips
├── docs/
│   └── PREPRINT_TOFU_TO_SHIROREKHA.md # Companion 6-part research preprint on script erasure & tactile geometry
└── test/
    └── devanagari-odyssey.test.mjs   # Gates D1–D6 deterministic & WCAG-AAA contrast verification suite
```

## 🛠 Roadmap & Falsification Gates

* **Gate D1 (`FP_OPS = 0`):** Zero-float `Q16.16` traveler kinematics, 14-segment Verlet nib, and inverse-velocity bristle tapering.
* **Gate D2 (Zero-Tofu Manifest):** Explicit `Q16.16` stroke paths for all 9 *Navarasa* gates (`शृङ्गार` → `शान्त`).
* **Gate D3 (*Śirorekhā* Binding & Loop Guard):** Topological stroke-order recognizer requiring the crowning headline bar last—while honoring broken-headline exceptions (`ध`, `भ`, `श`).
* **Gate D4 (`WCAG-AAA >= 7.0:1` Surface & Pigment Lock):** Automated relative-luminance check verifying every text, guide node, and mineral pigment against both `#F7F3E8` *Washi* and `#0A0E17` Midnight Slate.
* **Gate D5 (`<= 780 Hz` Audio Ceiling):** Mute-by-default WebAudio pentatonic engine routed through a master `780 Hz` biquad low-pass filter.
* **Gate D6 (`1:1` Non-Visual Parity):** Full keyboard stroke execution (`C`, `|`, `M`, `-`), `aria-live="polite"` announcements, and 5-cell Braille status bar.

## 🤝 Lineage & License

* **Author & Maintainer:** Borealis Serenity Hedling ([`@Borealiscodes`](https://github.com) • ORCID: `0009-0004-7968-5707`)
* **Architectural Predecessors:** [`Cosmic-Ballet-Traversal`](https://github.com), [`Zen-Shodo-Koan-Brush-Sanctuary`](https://github.com), [`Okami-Shodo-Enso-Canvas`](https://github.com), and [`starlight-navarasa`](https://github.com)
* **License:** MIT License
