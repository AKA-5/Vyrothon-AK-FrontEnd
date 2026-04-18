# CipherStack — Usage Guide

## Interface Overview

```
+---------------------+----------------------------------------------+
|  SIDEBAR            |  PIPELINE CANVAS                             |
|                     |                                              |
|  CipherStack        |  [ Node 1: Caesar  — shift: 3          ]    |
|  Add Node:          |       Input:  "hello world"                  |
|  [ + Caesar   ]     |       Output: "khoor zruog"                  |
|  [ + XOR      ]     |                    ↓                         |
|  [ + Vigenère ]     |  [ Node 2: XOR  — key: "secret"        ]    |
|                     |       Input:  "khoor zruog"                  |
|  Pipeline: 3 ✓      |       Output: "0a1e0b091c..."                |
|                     |                    ↓                         |
|                     |  [ Node 3: Vigenère  — key: "key"      ]    |
|                     |       Input:  "0a1e0b091c..."                |
|                     |       Output: "ykbbu..."                     |
+---------------------+----------------------------------------------+
|  PLAINTEXT INPUT    |  CIPHER OUTPUT                               |
|  hello world        |  ykbbu...                                    |
+---------------------+----------------------------------------------+
|         [ 🔒 ENCRYPT ]   [ 🔓 DECRYPT ]   [ Clear ]               |
+---------------------------------------------------------------------+
```

---

## Step-by-Step: Encrypting Text

### 1. Type your plaintext
Click the **PLAINTEXT INPUT** textarea (bottom left) and type or paste the text you want to encrypt.

> Example: `The quick brown fox`

### 2. Check your pipeline
By default, CipherStack loads with 3 nodes: Caesar → XOR → Vigenère. You can use these as-is or customize them.

The sidebar shows **"Pipeline: 3 nodes ✓"** — the green checkmark means you're ready to run.

### 3. Click ENCRYPT
Click the **🔒 ENCRYPT** button. The pipeline runs forward:

```
"The quick brown fox"
        ↓  Caesar (shift: 3)
"Wkh txlfn eurzq ira"
        ↓  XOR (key: "secret")
"3a2b1c..."   (hex)
        ↓  Vigenère (key: "key")
"final ciphertext"
```

Each node card updates with:
- **Input:** what it received
- **Output:** what it produced

The final result appears in the **CIPHER OUTPUT** area.

### 4. Read your ciphertext
The CIPHER OUTPUT textarea now contains your encrypted text. You can copy it from there.

---

## Step-by-Step: Decrypting Text

### Option A — Decrypt immediately after encrypting
After encrypting, simply click **🔓 DECRYPT**. CipherStack reads the ciphertext from the output area and reverses the pipeline:

```
"final ciphertext"
        ↓  Vigenère DECRYPT (key: "key")
"3a2b1c..."
        ↓  XOR DECRYPT (key: "secret")
"Wkh txlfn eurzq ira"
        ↓  Caesar DECRYPT (shift: 3)
"The quick brown fox"   ← original plaintext recovered
```

### Option B — Decrypt ciphertext from somewhere else
1. Paste your ciphertext directly into the **CIPHER OUTPUT** textarea
2. Make sure your pipeline nodes are configured with the **same settings** used during encryption (same shifts, same keys, same node order)
3. Click **🔓 DECRYPT**

> ⚠️ If the node configuration or order doesn't match what was used to encrypt, you'll get garbled output — not an error. The ciphers themselves will still run; they just won't recover the original text.

---

## Managing Nodes

### Adding a Node
Click any of the three buttons in the sidebar:
- **Caesar** — adds a Caesar cipher node (default shift: 3)
- **XOR** — adds an XOR cipher node (default key: "secret")
- **Vigenère** — adds a Vigenère cipher node (default key: "key")

The new node appears at the **bottom** of the pipeline.

### Reordering Nodes
Each node card has **▲ up** and **▼ down** arrow buttons in the header. Click them to swap a node with its neighbor.

> The encryption result changes completely when you reorder nodes — order matters!

### Configuring a Node
Click the **⚙ tune** icon on any node card. A modal dialog opens with the config inputs for that cipher:

| Cipher | Config Field | Valid Values |
|--------|-------------|--------------|
| Caesar | Shift | Integer from -25 to 25 |
| XOR | Key | Any non-empty string |
| Vigenère | Key | Letters only (A–Z, a–z) |

Click **Save** to apply. The node card updates with the new config chips.

### Deleting a Node
Click the **🗑 delete** icon on any node card. The node is removed immediately.

> If you drop below 3 nodes, the pipeline status shows a warning and you won't be able to run until you add more nodes.

---

## Understanding Node Output Display

After running the pipeline, each node card shows:

```
┌─────────────────────────────────────────┐
│  Node 2: XOR                    ⚙ ↑ ↓ 🗑 │
│  key: "secret"                           │
│                                          │
│  Input:  khoor zruog                     │
│  Output: 0d1a0c0b19...                  │
└─────────────────────────────────────────┘
```

- **Input** — the text this node received (the previous node's output)
- **Output** — the text this node produced (becomes the next node's input)
- Long strings are truncated with `...` in the display, but the full value is passed through the pipeline

---

## Tips & Common Mistakes

**Tip: Negative Caesar shifts work**  
A shift of `-3` is the same as a shift of `23`. Both are valid. This means Caesar can also be used to "decrypt-shift" at the encrypt stage.

**Tip: XOR output is always hex**  
The XOR cipher outputs a hex-encoded string (e.g. `"6b656f"`). This becomes the input to the next node. If Vigenère follows XOR, it will only shift the hex characters that happen to be letters (a–f) and pass digits through unchanged.

**Tip: Key length doesn't matter for Vigenère**  
The key cycles automatically. `"ab"` and `"ababababab"` behave identically.

**Common mistake: Changing config before decrypting**  
If you encrypt with Caesar shift `3` and then change it to `5` before decrypting, you will not recover your original text. Always decrypt with the exact same configuration used to encrypt.

**Common mistake: Reordering nodes between encrypt and decrypt**  
The decrypt pass reverses the node order automatically — but only if you haven't manually reordered the nodes between the two operations. If you reorder nodes, the decrypt pass uses the new order reversed.

---

## Clearing the Workspace

Click **Clear** to reset:
- Input textarea → empty
- Output display → empty
- All node Input/Output rows → "Not run yet"

Node configurations and pipeline order are **not** affected by Clear.
