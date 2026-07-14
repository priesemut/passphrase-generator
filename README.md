# Passphrase Generator

A fully offline, browser-based passphrase generator built on the Diceware method.  
Everything runs in a single HTML file — no server, no network requests, no dependencies.

---

## Motivation

Most online passphrase generators send requests to a server or rely on third-party
scripts. This tool was created to offer the security of Diceware with the convenience of
a polished web UI, while ensuring that no generated passphrase ever leaves the device.

The feature set is modelled on the [Keeper Security passphrase generator](https://www.keepersecurity.com/features/passphrase-generator/), with additions:
multi-language wordlists, configurable digit count, a randomised number position,
and a randomised symbol position.

---

## Requirements

| Requirement | Detail |
|---|---|
| Wordlist — English | [EFF Large Wordlist](https://www.eff.org/files/2016/07/18/eff_large_wordlist.txt) — 7,776 words |
| Wordlist — German | [diceware-wordlist-german](https://github.com/bjoernalbers/diceware-wordlist-german) — 7,776 words |
| Randomness | `crypto.getRandomValues()` exclusively — no `Math.random()` |
| Distribution | Single self-contained `.html` file, fully offline |
| UI | Two-column layout: controls left, generated passphrases right |
| Languages | English (default) and German; auto-detected from `navigator.language` |

### Passphrase options

- **Word count** — 3–10 words (default 5)
- **Passphrases** — 1–20 generated at once (default 10)
- **Word separator** — dash, dot, space, underscore, none, or custom
- **Capitalise / ALL CAPS** — mutually exclusive toggles
- **Add number** — 1–4 digits, placed at a random word position, no own separator
- **Add symbol** — one character drawn from a 16-char shell-safe set, placed at a
  different random word position, no own separator

---

## Design decisions

### Diceware equivalence

Traditional Diceware assigns each word a five-digit code where every digit runs 1–6,
giving 6⁵ = 7,776 possible codes. The code generates a uniform integer in [0, 7776)
via rejection sampling, which is mathematically equivalent to rolling five physical dice.
Each word is chosen independently (*with* replacement), matching the Diceware spec.

### Rejection sampling — eliminating modulo bias

Naïvely computing `randomUint32 % max` is non-uniform when `max` does not evenly
divide 2³². The implementation avoids this with standard rejection sampling:

```js
function rand(max) {
  const buf  = new Uint32Array(1);
  const ceil = Math.floor(0x100000000 / max) * max;   // largest multiple of max in [0, 2^32)
  do { crypto.getRandomValues(buf); } while (buf[0] >= ceil);
  return buf[0] % max;
}
```

Values in `[ceil, 2³²)` are discarded. The remaining values split exactly into `max`
buckets of equal size, guaranteeing a uniform distribution.

### Number placement

The number is appended directly to one of the words (chosen uniformly at random),
without a separator of its own. This distinguishes it visually from surrounding
separators while contributing position entropy (`log₂(wordCount)` bits).

### Symbol placement

The symbol is appended to a different word than the number (guaranteed by a rejection
loop on position selection). Like the number, it has no own separator, so both
additions are seamlessly embedded in the phrase rather than tacked on at the end.

### Symbol set

```
@ # % ^ - _ = + : . , ~ [ ] { }   (16 characters)
```

This set avoids characters with special meaning in POSIX shells and regex engines
(`!`, `$`, `*`, `?`, `&`, `|`, `;`, `<`, `>`, `\`, `"`, `'`, `` ` ``), making
generated passphrases safe to copy-paste into terminals and configuration files.

### Browser language detection

```js
const browserLang = (navigator.language || 'en').slice(0, 2).toLowerCase();
S.lang = browserLang === 'de' ? 'de' : 'en';
```

Any `de-*` locale selects German; everything else defaults to English.

---

## Entropy analysis

All entropy values assume the attacker knows the exact configuration (word count,
digit count, whether a number and/or symbol was added).

### Per-word entropy

Both wordlists contain exactly 7,776 = 6⁵ entries with no duplicates.

```
H_word = log₂(7776) ≈ 12.93 bits/word
```

### Number entropy

```
H_number = digits × log₂(10)   (value)
         + log₂(wordCount)      (position)
```

For 2 digits and 5 words: 2 × 3.32 + 2.32 = **8.96 bits**

### Symbol entropy

```
H_symbol = log₂(16)             (character: 4.00 bits)
         + log₂(wordCount − 1)  (position, one slot taken by the number)
         or log₂(wordCount)     (if number is disabled)
```

For 5 words with number also active: 4.00 + log₂(4) = **6.00 bits**

### Default configuration (5 words, 2 digits, no symbol)

```
5 × 12.93 + 8.96 = 73.6 bits
```

NIST SP 800-63B considers 80+ bits adequate for offline attack scenarios. Increasing
to 6 words gives 86.5 bits.

### Maximum displayed strength

10 words + 4 digits + symbol (16 chars, 10 − 1 = 9 position choices):

```
10 × 12.93 + 4 × 3.32 + log₂(10) + 4.00 + log₂(9) ≈ 155 bits
```

---

## Security review

A high-effort security review was conducted covering: CSPRNG correctness, Diceware
algorithm fidelity, entropy formula accuracy, symbol set quality, and browser
best-practices.

### Findings and outcomes

| Severity | Finding | Status |
|---|---|---|
| **Confirmed** | `randDigits(n)` enters an infinite loop for n ≥ 10 because `Math.pow(10, n) > 2³²` collapses the rejection-sampling ceiling to zero | **Fixed** — guard added: `if (n < 1 \|\| n > 9) throw new RangeError(...)` |
| **Confirmed** | Original symbol pool (`!@#$%^&*?`, 9 chars, 3.17 bits) included shell metacharacters and was smaller than necessary | **Fixed** — expanded to 16-char shell-safe set (4.00 bits, +0.83 bits) |
| **Plausible** | `rand(0)` exits the rejection loop immediately (NaN comparison is always false) and returns NaN, which silently propagates to list indexing | **Latent** — unreachable via UI (wordlist = 7,776; word-count slider min = 3); a guard (`if (max < 1) throw`) would make future misuse loud |
| **Plausible** | All generated passphrases are stored as plain text in `data-plain` DOM attributes, readable by any browser extension with file-URL access | **Accepted** — inherent to the DOM copy-to-clipboard pattern; the offline `file://` context reduces but does not eliminate the risk |
| **Refuted** | Number position uses N slots instead of N + 1 (no "before first word" position) — entropy formula `log₂(N)` was claimed to be wrong | **Correct** — formula accurately reflects the implementation; design choice, not a bug |
| **Refuted** | Symbol always at end with no position entropy — entropy formula omits position bits | **Fixed by design change** — symbol is now placed at a random word position; entropy formula updated to include `log₂(N)` or `log₂(N − 1)` position bits |

### What the review confirmed is correct

- `crypto.getRandomValues()` is the sole source of randomness — `Math.random()` is
  absent from the entire file.
- Rejection sampling formula is textbook-correct and bias-free.
- Both wordlists contain exactly 7,776 entries with no duplicates.
- Entropy formula is accurate: position bits included for number, none for the (then
  deterministic) symbol position; corrected after the symbol was randomised.
- Word selection is with replacement, matching physical Diceware dice rolls.
- No network requests are made; all assets are embedded inline.

---

## Implementation notes

### File structure

Everything ships as a single `index.html` (~204 KB):

- **CSS** — inline `<style>` block; CSS Grid two-column layout, CSS custom properties
  for theming, `prefers-color-scheme` dark mode
- **Wordlists** — embedded as `const WL = { en: [...7776], de: [...7776] }`
- **JavaScript** — all logic inline before `</body>`

### Key functions

| Function | Purpose |
|---|---|
| `rand(max)` | Uniform integer in [0, max) via rejection sampling on `Uint32Array` |
| `randDigits(n)` | Zero-padded n-digit string via `rand(10ⁿ)` |
| `buildPhrase()` | Assembles one passphrase as a DOM fragment and a plain string |
| `generate()` | Renders all passphrases into the results column |
| `updateStrength()` | Recomputes entropy and updates the strength bar |
| `applyI18n(lang)` | Swaps all UI labels for the selected language |

### Layout

```
┌─────────────────────────┬──────────────────────────────────────┐
│  Controls               │  Generated passphrases               │
│  (minmax 300px, 2fr)    │  (3fr)                               │
│                         │                                      │
│  Language selector      │  1.  word-word42-word-word-word      │
│  Word count slider      │  2.  word-word-word-word#-word       │
│  Passphrase count       │  3.  …                               │
│  Separator pills        │  …                                   │
│  Options (toggles)      │  10. …                               │
│  Digit count pills      │                                      │
│  Entropy bar            │  [Generate new]   [Copy all]         │
└─────────────────────────┴──────────────────────────────────────┘
```

The grid collapses to a single column on narrow viewports via
`grid-template-columns: minmax(300px, 2fr) 3fr`.

### Copy to clipboard

Individual rows use `navigator.clipboard.writeText()`. The plain-text passphrase is
stored in `element.dataset.plain` for the click handler to read. A toast notification
confirms each copy action.

### Keyboard shortcuts

`Space` or `Enter` (when no form element is focused) regenerates all passphrases.
