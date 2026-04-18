# CipherStack — User Stories

## Epic 1: Pipeline Management

### US-01 — Add a cipher node
**As a** user,  
**I want to** click an "Add Node" button in the sidebar,  
**So that** I can add a new cipher stage to my pipeline.

**Acceptance Criteria:**
- Sidebar contains three buttons: "Caesar", "XOR", "Vigenère"
- Clicking any button appends a new node of that type to the bottom of the pipeline
- New node appears with default configuration values
- New node shows "Not run yet" as its output until the pipeline is executed
- Node slides into view with a subtle animation

---

### US-02 — Remove a cipher node
**As a** user,  
**I want to** delete any node from the pipeline,  
**So that** I can remove ciphers I no longer want.

**Acceptance Criteria:**
- Each node card has a delete icon button
- Clicking delete removes that node immediately
- Remaining nodes re-number correctly
- If deletion brings node count below 3, the pipeline status indicator updates to warn the user

---

### US-03 — Reorder cipher nodes
**As a** user,  
**I want to** move nodes up or down in the pipeline,  
**So that** I can change the order in which ciphers are applied.

**Acceptance Criteria:**
- Each node has an "up" and "down" arrow button
- Clicking "up" swaps the node with the one above it
- Clicking "down" swaps the node with the one below it
- The top node's "up" button is disabled (or does nothing)
- The bottom node's "down" button is disabled (or does nothing)
- Node order is visually updated immediately after reorder

---

### US-04 — Configure a cipher node
**As a** user,  
**I want to** change the configuration of any node (e.g. shift value or key),  
**So that** I can customize the encryption parameters.

**Acceptance Criteria:**
- Each node has a "configure" (tune) icon button
- Clicking it opens an inline modal (not a browser `prompt()`)
- Modal shows the correct input fields for that cipher type:
  - Caesar: numeric input for `shift`
  - XOR: text input for `key`
  - Vigenère: text input for `key`
- Modal has [Save] and [Cancel] buttons
- Clicking [Save] validates inputs, updates node config, closes modal
- Clicking [Cancel] or the backdrop closes the modal without changes
- If the pipeline has already been run, re-running happens automatically after save
- Config values are reflected as chips/badges on the node card

---

## Epic 2: Encryption & Decryption

### US-05 — Encrypt plaintext through the pipeline
**As a** user,  
**I want to** type plaintext into the input area and click Encrypt,  
**So that** my text is processed through all cipher nodes in order and I see the final ciphertext.

**Acceptance Criteria:**
- Input textarea accepts any text
- Clicking [Encrypt] runs the pipeline forward (node 0 → node N)
- Each node card updates to show the text it received (Input) and what it produced (Output)
- Final ciphertext appears in the output display area
- Output area flashes green briefly to indicate success
- Requires minimum 3 nodes; shows error if fewer

---

### US-06 — Decrypt ciphertext through the pipeline
**As a** user,  
**I want to** click Decrypt to reverse the pipeline,  
**So that** I can recover the original plaintext from ciphertext.

**Acceptance Criteria:**
- Decrypt reads from the output display area (so user can also paste ciphertext manually)
- Pipeline runs in reverse order (node N → node 0), each applying its decrypt operation
- Recovered plaintext appears in the output area
- Output area flashes amber briefly to indicate decrypt mode
- Each node card updates with its decrypt-step input and output
- Requires minimum 3 nodes; shows error if fewer

---

### US-07 — Verify round-trip correctness
**As a** user,  
**I want to** encrypt text and then immediately decrypt the result,  
**So that** I get back my exact original input.

**Acceptance Criteria:**
- `decrypt(encrypt(anyText))` === exact original text for all valid inputs
- Works with letters, numbers, symbols, spaces, mixed case
- Works with all three cipher types in any combination and order

---

### US-08 — See intermediate outputs per node
**As a** user,  
**I want to** see what each node received and produced after running the pipeline,  
**So that** I can understand how my text transforms at each stage.

**Acceptance Criteria:**
- Every node card shows two rows: "Input:" and "Output:"
- These update after every Encrypt or Decrypt run
- Long text is truncated with ellipsis to keep the UI clean
- Before the first run, both rows show "Not run yet"

---

## Epic 3: Validation & Error Handling

### US-09 — Blocked from running with fewer than 3 nodes
**As a** user,  
**I want to** see a clear error if I try to run the pipeline with fewer than 3 nodes,  
**So that** I understand the minimum requirement.

**Acceptance Criteria:**
- Clicking Encrypt or Decrypt with < 3 nodes shows an error banner
- Error message: "Add at least 3 cipher nodes to run the pipeline"
- Banner appears at the top of the pipeline canvas
- Banner auto-dismisses after 4 seconds

---

### US-10 — Invalid cipher configuration is caught before running
**As a** user,  
**I want to** see a specific error if a node has an invalid config,  
**So that** I know exactly what to fix.

**Acceptance Criteria:**
- XOR node with empty key → "XOR key cannot be empty"
- Vigenère node with non-letter key (e.g. "123") → "Vigenère key must contain only letters (A–Z)"
- Caesar node with shift outside -25 to 25 → "Caesar shift must be between -25 and 25"
- The failing node's card is highlighted with a red border
- Error banner identifies the issue clearly

---

## Epic 4: UI & Experience

### US-11 — Clear the workspace
**As a** user,  
**I want to** clear all inputs and outputs with one click,  
**So that** I can start fresh without manually deleting text.

**Acceptance Criteria:**
- [Clear] button resets the input textarea to empty
- Output display clears
- All node cards reset their Input/Output rows to "Not run yet"
- Node configurations and order are preserved (only data is cleared)

---

### US-12 — See pipeline status at a glance
**As a** user,  
**I want to** see whether my pipeline is ready to run,  
**So that** I don't have to count nodes manually.

**Acceptance Criteria:**
- Sidebar shows "Pipeline: N nodes"
- Green checkmark shown when N ≥ 3
- Red warning icon shown when N < 3
- Updates immediately when nodes are added or removed

---

### US-13 — Use the app on a tablet
**As a** user on a tablet (768px–1023px screen),  
**I want to** use the app comfortably,  
**So that** the layout doesn't break on smaller screens.

**Acceptance Criteria:**
- Sidebar collapses to a horizontal top strip with icon + label buttons
- Pipeline canvas fills the full width below
- Input and output panels stack vertically
- No horizontal scrollbar appears
- All buttons and icons remain tappable
