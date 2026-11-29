# Electronic Voting Machine (Digital Logic Design)

A two-candidate electronic voting machine designed and simulated in NI Multisim for a Digital Logic Design open-ended lab (MUET, Department of Telecommunication Engineering, BS Cyber Security).

Each candidate has an independent vote-count circuit; a 4-bit magnitude comparator continuously checks both totals and lights up whichever candidate is ahead, or indicates a tie.

![Circuit diagram](circuit-diagram.png)

## Demo

![Demo of all four test cases](demo.gif)

*(Cycles through the four simulated test cases below — screenshots taken directly from Multisim, not a live recording.)*

## How it works

The circuit has two identical counting sections — one per candidate — feeding a shared comparator:

1. **Vote input** — each candidate has a push button. Every press sends one clock pulse to that candidate's counter.
2. **Counting (74LS90)** — the pulse advances a 74LS90 decade counter by one, cycling through decimal states 0–9 and outputting the result as 4-bit BCD (Binary-Coded Decimal).
3. **Display decoding (74LS47)** — each counter's BCD output feeds a 74LS47 decoder/driver, which converts it into the seven segment-control signals needed to light the correct digit.
4. **Display (7-segment)** — a common-anode seven-segment display shows that candidate's live vote count.
5. **Comparison (7485)** — both counters' 4-bit BCD values are also fed directly into a 7485 magnitude comparator, which continuously evaluates which total is larger (or if they're equal) and drives the matching output line.

### IC roles and connections

| IC | Type | Role in this circuit |
|---|---|---|
| **74LS90** (×2) | Sequential | Decade counter (0–9). Clock input comes from the candidate's push button; output is a 4-bit BCD count that feeds both the 74LS47 decoder and the 7485 comparator. |
| **74LS47** (×2) | Combinational | BCD-to-7-segment decoder/driver. Takes the counter's 4-bit BCD value and drives the correct segments (a–g) on a common-anode display. |
| **7485** (×1) | Combinational | 4-bit magnitude comparator. Takes Candidate A's BCD value on its "A" inputs and Candidate B's on its "B" inputs; outputs `A>B`, `A=B`, `A<B`. Cascade inputs are set for standalone use: `A=B` cascade HIGH, `A>B`/`A<B` cascade LOW. |

The 74LS90s are **sequential** circuits — their output depends on the clock history, not just the current input. The 74LS47s and the 7485 are **combinational** — their output depends only on their current inputs, with no memory of past state.

## 7485 comparator truth table (as used here)

| Candidate A count (A) | Candidate B count (B) | Active output | Meaning |
|---|---|---|---|
| A > B | — | `A>B` | Candidate A winning |
| A = B | — | `A=B` | Equal votes |
| A < B | — | `A<B` | Candidate B winning |

## Tested cases (screenshots from the actual Multisim simulation)

| Test | Candidate A | Candidate B | Expected result | Screenshot |
|---|---|---|---|---|
| 1 | 5 | 3 | Candidate A winning (A>B) | `test-case-1-A-winning.png` |
| 2 | 2 | 6 | Candidate B winning (A<B) | `test-case-2-B-winning.png` |
| 3 | 4 | 4 | Equal votes (A=B) | `test-case-3-equal.png` |
| 4 | 0 | 0 | Equal votes (A=B) | `test-case-4-equal-zero.png` |

**Test 1 — Candidate A winning (5 vs 3):**

![Test case 1](test-case-1-A-winning.png)

**Test 2 — Candidate B winning (2 vs 6):**

![Test case 2](test-case-2-B-winning.png)

**Test 3 — Equal votes (4 vs 4):**

![Test case 3](test-case-3-equal.png)

**Test 4 — Equal votes, zero (0 vs 0):**

![Test case 4](test-case-4-equal-zero.png)

## Components used

| Component | Qty | Function |
|---|---|---|
| 74LS90 decade counter | 2 | Counts votes for Candidate A and B independently |
| 74LS47 BCD-to-7-segment decoder | 2 | Converts each counter's BCD output for display |
| Common-anode 7-segment display | 2 | Displays each candidate's vote count |
| 7485 4-bit magnitude comparator | 1 | Compares the two vote totals |
| Push buttons | 2 | Provide vote pulses to the counters |
| Logic indicators, +5V, GND | — | Show comparison result, power the ICs |

## Key concepts demonstrated

- **Sequential logic** — the 74LS90 counters, whose output depends on prior state and clock pulses
- **Combinational logic** — the 74LS47 decoders and 7485 comparator, whose outputs depend only on current inputs
- **BCD (Binary-Coded Decimal)** representation and decoding
- **Magnitude comparison** between two multi-bit values

## Files

- `voting_machine.ms14` — the Multisim circuit file (requires **NI Multisim 14.x** or compatible to open and simulate)
- `circuit-diagram.png` — full schematic, no votes cast
- `test-case-*.png` — screenshots of the four simulated test cases
- `demo.gif` — all four test cases cycled into one animated image
- `DLD_OEL.pdf` — full lab report (objective, methodology, components, test cases, discussion, conclusion)

## Limitations / possible future enhancements

- Only counts 0–9 per candidate (one BCD digit) — a second digit stage would be needed to count beyond 9
- No switch debouncing — a single button press can register multiple counts due to mechanical bounce
- No reset control to clear vote counts before a new session
- No lock/enable mechanism to prevent repeated or unauthorized voting
- Currently supports exactly two candidates; a third would require expanding the counting and comparison logic

## Author

Mohsin Muneer — BS Cyber Security, Dept. of Telecommunication Engineering, Mehran University of Engineering & Technology (MUET), Jamshoro
