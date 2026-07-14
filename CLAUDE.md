# CLAUDE.md — Passphrase Generator

## What this project is

A single-file offline passphrase generator (`index.html`, ~204 KB).
Everything — CSS, JavaScript, and both full 7,776-word wordlists — is embedded inline.
There is no build step, no package manager, no server, and no network requests at runtime.

## Absolute constraints

- **Never introduce external resources.** No CDN links, no `fetch()`, no WebSockets.
  The browser's Content Security Policy for `file://` already blocks them; the design
  requires it. All assets must be embedded as inline code or data URIs.
- **Never use `Math.random()`.** All randomness must go through `crypto.getRandomValues()`.
  Grep for `Math.random` before any commit to confirm it is absent.
- **Never split into multiple files.** The deliverable is `index.html` only. Users share
  and run a single file; splitting breaks that contract.

## File layout (inside index.html)

```
<style>          CSS — custom properties, grid layout, component styles
</style>

<body>           HTML structure only — no inline event handlers except where required
  ...            by legacy compatibility (onclick= on dynamically created elements)

<script>
  const WL = {en:[...7776 words...], de:[...7776 words...]};  // ~167 KB as one line

  const SYMS = '...';    // symbol pool — 16 chars, shell-safe
  const S = {...};       // mutable settings state object

  function rand(max)        // CSPRNG — see "Cryptographic rules" below
  function randDigits(n)    // zero-padded n-digit string
  function buildPhrase()    // one passphrase → {frag: DocumentFragment, plain: string}
  function mk(tag,cls,text) // createElement helper
  function generate()       // renders all S.passes passphrases into the DOM
  function regenerate()     // adds spinner animation then calls generate()
  function updateStrength() // recomputes entropy bits, updates strength bar
  function updateSlider(id) // fills slider track with accent colour
  function setLang(lang)    // switches language, re-renders if results exist
  function onCount(val)     // word count slider handler
  function onPcount(val)    // passphrase count slider handler
  function setSep(...)      // separator pill handler
  function onToggle()       // options checkbox handler (cap/upper/num/sym)
  function setDigits(n,btn) // digit count pill handler
  function copyRow(...)     // copy single passphrase to clipboard
  function copyAll()        // copy all passphrases to clipboard
  function applyI18n(lang)  // swaps all UI text for the given language
  const i18n = {en:{...}, de:{...}};   // all UI strings, keyed by language code

  // Init block — slider fills, browser language detection, generate()
</script>
```

## Cryptographic rules — do not change without understanding these

### rand(max)

```js
function rand(max) {
  const buf  = new Uint32Array(1);
  const ceil = Math.floor(0x100000000 / max) * max;
  do { crypto.getRandomValues(buf); } while (buf[0] >= ceil);
  return buf[0] % max;
}
```

This is textbook rejection sampling. `ceil` is the largest multiple of `max` that fits
in [0, 2³²). Values in [ceil, 2³²) are discarded so that the accepted range splits
evenly into `max` buckets — no modulo bias. Do not simplify this; any change requires
re-proving uniformity.

**Constraint:** `max` must satisfy `1 ≤ max ≤ 2³²`. For `max > 2³²`, the floor
collapses to zero and the loop becomes infinite. The guard in `randDigits` enforces
`n ≤ 9` (10⁹ < 2³² < 10¹⁰) to prevent this. If you raise the digit cap beyond 9,
you must change the underlying approach (e.g. generate two 32-bit values).

### randDigits(n)

```js
function randDigits(n) {
  if (n < 1 || n > 9) throw new RangeError('digits must be 1–9');
  return String(rand(Math.pow(10, n))).padStart(n, '0');
}
```

The `RangeError` guard is intentional — without it, `n ≥ 10` causes an infinite loop
in `rand()`. The UI caps digits at 4; keep the guard in place regardless.

### Symbol set (SYMS)

```js
const SYMS = '@#%^-_=+:.,~[]{}';   // 16 chars → log₂(16) = 4.00 bits
```

This set deliberately excludes POSIX shell metacharacters: `!`, `$`, `*`, `?`, `&`,
`|`, `;`, `<`, `>`, `\`, `"`, `'`, `` ` ``. Do not add those characters back.
If expanding, confirm every new character is safe in bash/zsh interactive sessions.

### Entropy formula (updateStrength)

```js
let bits = S.words * Math.log2(WL[S.lang].length);          // 12.93 bits/word
if (S.num) bits += S.digits * Math.log2(10)                 // digit value
                +  Math.log2(S.words);                       // digit position
if (S.sym) bits += Math.log2(SYMS.length)                   // symbol character
                +  Math.log2(S.num ? Math.max(1, S.words - 1) : S.words);  // symbol position
```

- Number position: uniform over N word slots → `log₂(N)` bits.
- Symbol position: uniform over the remaining slots (N−1 when a number also exists,
  N otherwise) → adjusted `log₂()` term.
- Symbol character has no position entropy in the old design; it now does because
  the symbol is placed at a random word position (different from the number's position).
- If you add another embedded token (e.g. a second symbol), extend the formula the
  same way: `log₂(remaining slots)` for position, `log₂(pool size)` for value.

## Wordlists

Both lists must have exactly 7,776 = 6⁵ entries (one per possible five-dice roll).
The EN list is the EFF Large Wordlist; the DE list is `wordlist-german-diceware.txt`
from github.com/bjoernalbers/diceware-wordlist-german.

If you need to regenerate `index.html` from updated wordlists (e.g. to add a third
language), the practical approach is:

1. Write an HTML/CSS/JS template with a `WORDLIST_PLACEHOLDER` comment where the
   `const WL = {...};` line will go.
2. Build the new `WL` object as a separate JS snippet.
3. Inject with Python: `content.replace('WORDLIST_PLACEHOLDER', wl_js)`.

The wordlists are ~167 KB as a single line — do not attempt to edit them by hand or
with the Edit tool. Read the whole file only when the non-wordlist JS needs inspection;
prefer `grep -n` to locate line numbers first.

## Adding a new language

1. Obtain a 7,776-word Diceware list for the target language.
2. Add the words as a new key in `WL`: `const WL = { en:[...], de:[...], fr:[...] }`.
3. Add a language button in the HTML (follow the `langEn`/`langDe` pattern).
4. Add a full entry in the `i18n` object with all required keys (copy from `en` and
   translate).
5. Update `setLang()` to handle the new code.
6. Update the browser-detection block in the init section.
7. Run `grep -c '"' index.html` to do a rough sanity check that word count looks right
   (each new list adds ~7,776 quoted strings).

## CSS conventions

- Custom properties are defined on `:root`; use them, never hard-code hex values.
- The two-column layout uses `grid-template-columns: minmax(300px, 2fr) 3fr`.
  Both grid children have `min-width: 0` to prevent track overflow.
- Toggle options use `repeat(auto-fill, minmax(200px, 1fr))` so narrow viewports
  collapse to one column without overflow.
- Labels inside toggles use `overflow: hidden; text-overflow: ellipsis; white-space: nowrap`
  to handle long German compound words gracefully.

## i18n convention

All user-visible strings live in `i18n.en` and `i18n.de`. `applyI18n(lang)` calls
`document.getElementById(id).textContent = value` for each key. If you add a new UI
element that contains text, give it an `id`, add the string to both language objects,
and add a line to `applyI18n`.

## Known plausible issues (accepted, not fixed)

- `rand(0)` exits the rejection loop immediately (NaN comparison is always false) and
  returns NaN rather than throwing. This is unreachable via the UI but the function has
  no explicit guard. If `rand` is ever called from new code paths, add
  `if (max < 1) throw new RangeError('max must be ≥ 1')` at the top.
- All generated passphrases are stored as plain text in `element.dataset.plain` for
  the clipboard handler. Any browser extension with `<all_urls>` and file-URL access
  can read them via `querySelectorAll('[data-plain]')`. This is an accepted tradeoff of
  the DOM copy-to-clipboard pattern.
