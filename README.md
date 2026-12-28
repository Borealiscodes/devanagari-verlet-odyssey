# 🪷 देवनागरी Verlet Odyssey (`devanagari-verlet-odyssey`)

> **🚧 UNDER CONSTRUCTION — EARLY SCAFFOLDING (`v0.1.0-alpha`) 🚧**  
> *This repository is an active, offline-first prototype in early scaffolding. Core `Q16.16` Verlet ribbon physics, `akṣara` stroke paths, and `<= 780 Hz` WebAudio chimes are currently being wired up and verified against deterministic CI gates.*

**A zero-dependency, zero-float (`FP_OPS = 0`) cosmic traversal calligraphy game for learning to trace Devanagari script—uniting the 14-segment Verlet ribbon physics of [`Cosmic-Ballet-Traversal`](https://github.com) with the stroke classifier and `<= 780 Hz` sensory sanctuary of [`Zen-Shodo-Koan-Brush-Sanctuary`](https://github.com).**

---

## 🌱 Why This Repository Exists

This project was born out of two real-world moments of **digital script erasure** while building contemplative, offline-first creative tools:

1. **The "Tofu Box" (`U+0936`) in Continuous Integration:**  
   When rendering a `460×460` Sanskrit mandala avatar (`starlight-navarasa`) on a standard Ubuntu CI runner, the geometric lotus rendered cleanly—while the Sanskrit labels collapsed into rows of rectangular boxes containing hex digits (`0936 0943 0919...`), known in typography as **"tofu."** Because the container defaulted to `fonts-noto-core` instead of `fonts-noto-extra`, the system had no glyphs for Devanagari and printed raw Unicode addresses instead.
2. **LLM Refactoring Attrition:**  
   When asking a large language model to condense a Markdown profile section containing the nine *Rasas* (*Navarasa* / नवरस), the model restructured the table into a compact list and **silently deleted every Devanagari character** (`शान्त`, `शृङ्गार`, `वीर`), leaving behind only Western Latin transliterations (*Śānta*, *Śṛṅgāra*, *Vīra*).

If neither default Linux font stacks nor commercial LLMs can be trusted to preserve non-Latin scripts without explicit intervention, **we have to encode the script's geometry directly into our tools**. Instead of relying on fragile system fonts or multiple-choice flashcards, this game turns Devanagari characters into **tactile, zero-float constellations** that you trace with a flowing Verlet ribbon brush—crowned by the binding horizontal headline bar (**शिरोरेखा / *śirorekhā***)—to unlock harmonic gates across a calm twilight sky.

---

## 📜 Language vs. Script vs. Transliteration: Sanskrit, Devanagari & Latin IAST

A common blind spot in software—and AI summarization—is treating **Sanskrit**, **Devanagari**, and **Latin IAST** as interchangeable formats of the same text. They are three distinct layers:

| Layer | What It Is | Example (*Peace / Stillness*) | What Gets Lost When Substituted |
| :--- | :--- | :--- | :--- |
| **Sanskrit** (*Saṃskṛtam* / संस्कृतम्) | **The Spoken & Classical Language** — An ancient Indo-Aryan language with precise phonetic articulatory rules (*Śikṣā*) and rich philosophical vocabulary. | Spoken phonemes: `/ɕɑːn.t̪ɐ/` | Audio, prosody, and semantic nuance are lost when reduced to silent text. |
| **Devanagari** (देवनागरी) | **The Abugida Writing System** — A syllabic alphabet where consonants carry an inherent vowel (`a`), modifiers (*mātrās*) wrap around stems, clusters fuse into ligatures (*saṃyuktākṣara*), and words hang from a top headline bar (*śirorekhā*). | **शान्त** (`श` + `ा` + `न्` + `त`) | Spatial architecture, stroke flow, ligature topology, and visual cultural lineage vanish when replaced by Latin letters. |
| **Latin IAST** (*International Alphabet of Sanskrit Transliteration*) | **An Academic Phonetic Bridge** — A 19th/20th-century Romanized notation using diacritics (`ā`, `ṛ`, `ṅ`, `ś`, `ṣ`) so Western scholars can pronounce Sanskrit without reading Indian scripts. | ***Śānta*** | Helpful as a pronunciation aid, **not a replacement** for the script itself. Treating IAST as "good enough" erases the living visual orthography. |

---

## ⚙️ How LLMs and Software "Defaults" Quietly Choose What to Preserve

Erasure in modern computing rarely looks like an explicit ban. Instead, it happens through **silent defaults** baked into infrastructure and AI training pipelines:

* **Subword Tokenizer Economics (LLM Bias):** Commercial LLMs are trained predominantly on English and Latin-script data. In subword tokenizers, common English words or precomposed Latin characters take `1` token, whereas Devanagari consonant clusters and vowel *mātrās* (`शृङ्गार`) fragment into `4–8` tokens. When an LLM is asked to "summarize," "clean up," or "make concise," its optimization pressure treats high-token non-Latin scripts as expendable clutter while preserving low-token Latin approximations.
* **Minimalist Container Defaults (`fonts-noto-core`):** Cloud runners and mobile OS images ship with Basic Latin fonts preinstalled while treating South Asian, Southeast Asian, and Indigenous scripts as "extra" packages (`fonts-noto-extra`). Latin renders by default; everything else fails silently into tofu (`□`).
* **Static Text vs. Embodied Geometry:** Even when a font *does* load, a static glyph hides how a character is built—where the brush enters, how the vertical spine (*daṇḍa*) anchors the syllable, and how the *śirorekhā* seals the word last.

### Our Design Counter-Measures (`FP_OPS = 0`)
1. **Zero-Tofu Geometric Stroke Paths:** Every *akṣara* is stored as deterministic `Q16.16` integer control points (`manifests/navarasa_aksharas.jsonl`), rendering identically on air-gapped tablets and headless CI runners without external fonts.
2. **Locked `1:1` Tri-Modal Parity:** Devanagari paths, Latin IAST phonetic guides, `<= 780 Hz` VITS audio pronunciation, and `aria-live` Braille readouts are bound together in CI—no layer can be stripped without failing a deterministic gate.
3. **Calm Sensory Sanctuary:** No timers, no fail buzzers, no flashing particles—just damped `60 Hz` Verlet ribbon physics, `WCAG-AAA` contrast (`#0A0E17` Midnight Slate), and a `<= 780 Hz` low-pass filtered pentatonic soundscape.

---

## 📁 Planned Repository Scaffolding

```text
devanagari-verlet-odyssey/
├── index.html                        # Full-bleed twilight manifold, high-contrast stroke buttons & aria-live HUD
├── style.css                         # WCAG-AAA Midnight Slate (#0A0E17) palette & prefers-reduced-motion rules
├── package.json                      # Zero-dependency ESM manifest (npm test -> node --test)
├── LICENSE                           # MIT License
├── README.md                         # Origin story, Sanskrit/Devanagari/IAST guide & architectural roadmap
├── manifests/
│   └── navarasa_aksharas.jsonl       # 1:1 locked Devanagari, IAST, Q16.16 stroke paths & FNV-1a audio hashes
├── src/
│   ├── core-q16.js                   # Signed Q16.16 fixed-point math & lookup-table trigonometry (FP_OPS = 0)
│   ├── verlet-brush.js               # 14-segment damped Verlet ribbon nib & Navarasa chromatic ink
│   ├── akshara-classifier.js         # DANDA, VAKRA, MATRA & SHIROREKHA stroke recognizer & broken-loop guard
│   ├── devanagari-soundscape.js      # Mute-by-default <= 780 Hz D-E-G-A-B folk ensemble & spatial pitch glide
│   └── app.js                        # 60 Hz fixed-timestep loop, pointer/keyboard parity & reflection receipt
├── audio/
│   └── cues/                         # Content-hashed (FNV-1a) <= 780 Hz en_GB-alan-medium phonetic WAV clips
├── docs/
│   └── PREPRINT_TOFU_TO_SHIROREKHA.md # Companion 6-part research preprint on script erasure & tactile geometry
└── test/
    └── devanagari-odyssey.test.mjs   # Gates D1–D5 deterministic verification suite
```

---

## 🛠 Roadmap & Falsification Gates

* [ ] **Gate D1 (`FP_OPS = 0`):** Zero-float `Q16.16` traveler kinematics and 14-segment Verlet ribbon solver.
* [ ] **Gate D2 (Zero-Tofu Manifest):** Explicit `Q16.16` stroke paths for all 9 *Navarasa* gates (`शृङ्गार` → `शान्त`).
* [ ] **Gate D3 (*Śirorekhā* Binding & Loop Guard):** Multi-stroke grouping window requiring the crowning headline bar last—while honoring broken-headline exceptions (`ध`, `भ`, `श`).
* [ ] **Gate D4 (`<= 780 Hz` Audio Ceiling):** Mute-by-default WebAudio pentatonic engine routed through a master `780 Hz` biquad low-pass filter.
* [ ] **Gate D5 (`1:1` Non-Visual Parity):** Full keyboard stroke execution (`C`, `|`, `M`, `-`), `aria-live="polite"` announcements, and 5-cell Braille status bar.

---

## 🤝 Lineage & License

* **Author & Maintainer:** Borealis Serenity Hedling ([`@Borealiscodes`](https://github.com) • ORCID: `0009-0004-7968-5707`)
* **Architectural Predecessors:** [`Cosmic-Ballet-Traversal`](https://github.com), [`Zen-Shodo-Koan-Brush-Sanctuary`](https://github.com), and [`starlight-navarasa`](https://github.com)
* **License:** MIT License
