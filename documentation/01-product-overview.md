# CipherStack — Product Overview

## What is CipherStack?

CipherStack is a browser-based **cascade encryption builder** that lets users visually chain multiple cipher algorithms together into a sequential pipeline. Text fed into the pipeline passes through each cipher node in order, with each node's output becoming the next node's input — producing a layered, multi-algorithm encrypted result.

It is a single-file web application (one `index.html`) with no backend, no server, and no dependencies beyond two Google CDN resources (fonts + icons). It runs entirely in the browser.

---

## Who Is It For?

| Audience | Use Case |
|----------|----------|
| Computer science students | Understanding how layered encryption works |
| Developers & hobbyists | Experimenting with classical cipher combinations |
| Educators | Demonstrating encryption concepts interactively |
| Hackathon participants | Showcasing a functional security-themed tool |

---

## Core Concept: The Pipeline

The pipeline is a **visual chain of cipher nodes**. Each node represents one encryption algorithm with its own configurable parameters.

```
Plaintext Input
      ↓
  [ Caesar — shift: 3 ]
      ↓
  [ XOR — key: "secret" ]
      ↓
  [ Vigenère — key: "key" ]
      ↓
Ciphertext Output
```

- **Encrypt mode** passes text forward through the chain (top → bottom)
- **Decrypt mode** passes ciphertext backward through the chain (bottom → top), applying each cipher's reverse operation

Because each cipher fully processes the previous cipher's output, the combined result is significantly harder to reverse than any single cipher alone.

---

## The Three Supported Ciphers

### 1. Caesar Cipher
A substitution cipher that shifts each letter in the alphabet by a fixed number.

- **Config:** `shift` (integer, -25 to 25, default: 3)
- **Example:** `"hello"` + shift 3 → `"khoor"`
- **Notes:** Preserves letter case. Non-letter characters (numbers, symbols, spaces) pass through unchanged.

### 2. XOR Cipher
A bitwise cipher that XORs each character's ASCII code against a repeating key string.

- **Config:** `key` (any non-empty string, default: `"secret"`)
- **Output format:** Hex string (e.g. `"6b686f6f72"`)
- **Example:** `"khoor"` + key `"secret"` → hex-encoded bytes
- **Notes:** Produces hex output, so the output length is always 2× the input character count.

### 3. Vigenère Cipher
A polyalphabetic substitution cipher using a keyword to determine variable shifts per letter.

- **Config:** `key` (letters A–Z only, default: `"key"`)
- **Example:** Letters shifted by cycling key values; `A=0, B=1, ..., Z=25`
- **Notes:** Non-letters pass through unchanged. Key cycles repeatedly for long inputs.

---

## Key Guarantees

- **Round-trip correctness:** `decrypt(encrypt(text)) === text` for all inputs and any valid node configuration
- **Zero data retention:** Nothing leaves the browser — no API calls, no tracking, no storage
- **No build step:** Open `index.html` in any modern browser and it works instantly

---

## Technical Constraints

| Constraint | Detail |
|------------|--------|
| Minimum nodes | 3 nodes required to run the pipeline |
| Maximum nodes | No hard limit (pipeline scrolls) |
| Browser support | Modern desktop browsers (Chrome, Firefox, Edge, Safari) |
| Viewport | Desktop-first; tablet-friendly at 768px+ |
| Dependencies | Google Fonts CDN + Google Material Icons CDN only |
