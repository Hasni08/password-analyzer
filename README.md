# Password Strength Analyzer

A dependency-free, client-side tool that scores a password by **effective entropy**, not just character classes: it strips out dictionary words, keyboard walks and predictable patterns before estimating how long a crack would actually take.

**Live demo:** https://password-strength-checker-three-rosy.vercel.app/

![Password Strength Analyzer](docs/screenshot.png)

## Features

- **0–100 strength score** with an animated SVG ring and five level labels (Very Weak → Very Strong)
- **Effective entropy** — Shannon entropy minus penalties for every pattern found
- **Pattern detection**
  - Common / breached password dictionary (~150 entries) with start/end variant matching
  - Leet-speak decoding (`p@ssw0rd` → `password`) before dictionary lookup
  - Keyboard walks across QWERTY, AZERTY, QWERTZ and numpad layouts (`qwerty`, `1qaz`, `asdf`)
  - Sequential runs (`abcd`, `4321`) in either direction
  - Repeated characters (`aaaa`) and repeated blocks (`abcabc`)
  - Date-like strings (`12/03/2026`, `20261203`, `03122026`)
- **Crack-time estimates** for four attack models
  | Model | Guess rate |
  |:--|:--|
  | Online, throttled | 100 / sec |
  | Offline MD5/SHA (GPU) | 10 B / sec |
  | Offline bcrypt | 10 K / sec |
  | GPU cluster | 100 B / sec |
- **Character composition** donut (lowercase / uppercase / digits / symbols) plus length, unique-character and character-type stats
- **Password generator** — 20 characters from `crypto.getRandomValues()`, one of each class, shuffled, excluding ambiguous characters (`l`, `I`, `O`, `0`, `1`)
- Clipboard copy with a `document.execCommand` fallback, and a visibility toggle
- **100% client-side** — no backend, no storage, no analytics; the password never leaves the page

## How the score is calculated

```
score = min(30, length × 2)                  # length
      + characterTypes × 5                   # up to 20
      + effectiveEntropy / 128 × 40          # up to 40
      + (uniqueChars / length) × 10          # up to 10
      − patternPenalties                     # up to 40
score = clamp(score, 0, 100)
```

| Score | Level |
|:--|:--|
| 1–20 | Very Weak |
| 21–40 | Weak |
| 41–60 | Fair |
| 61–80 | Strong |
| 81–100 | Very Strong |

Pattern penalties: **critical** (breached password, keyboard walk) 15 each, **warning** (common word, sequence, repetition, date) 8 each, **info** (leet substitutions) 3 each. Effective entropy is what the crack-time cards use: `2^bits` guesses against the modelled guess rate.

## Run it locally

No build step, no install:

```bash
# open the file directly
start index.html

# or serve it
python -m http.server 8000
# → http://localhost:8000
```

## Project structure

```
index.html   # layout and UI
app.js       # analysis engine, scoring, rendering, generator
style.css    # theme, animations, component styles
docs/        # README screenshot
```

## Tech

HTML5 · CSS3 (custom properties, `backdrop-filter`) · vanilla JavaScript (ES5-compatible, no framework) · Canvas 2D · SVG · Web Crypto API · Tailwind via CDN (layout utilities only) · Font Awesome · Space Grotesk / JetBrains Mono

## Limitations

The dictionaries and pattern rules are heuristics, not a guarantee. Crack times assume an attacker knows the true effective entropy and can brute-force that keyspace at the listed rate — treat them as order-of-magnitude estimates, not exact predictions. The bundled password list is a small sample; a production tool would check against a breach corpus such as Have I Been Pwned's k-anonymity API.

---

Built by [Hassan Javaid](https://github.com/Hasni08)
