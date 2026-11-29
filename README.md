# Electronic Voting Machine (Digital Logic Design)

A two-candidate electronic voting machine designed and simulated in NI Multisim for a Digital Logic Design open-ended lab (MUET, Department of Telecommunication Engineering, BS Cyber Security).

Each candidate has an independent vote-count circuit; a comparator continuously checks both totals and lights up whichever candidate is ahead, or indicates a tie.

![Circuit schematic](project.jpeg)

## How it works

- Pressing a candidate's push button sends one clock pulse to their **74LS90 decade counter**, advancing the vote count by one (counts 0–9).
- Each counter's 4-bit BCD output feeds a **74LS47 BCD-to-7-segment decoder**, which drives a **common-anode 7-segment display** showing that candidate's current vote total.
- Both counters' BCD values are also fed into a **7485 4-bit magnitude comparator**, which continuously compares the two totals and drives one of three output indicators:
  - `A > B` → Candidate A winning
  - `A < B` → Candidate B winning
  - `A = B` → Equal votes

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

## Tested cases

| Candidate A | Candidate B | Expected result |
|---|---|---|
| 5 | 3 | Candidate A winning (A>B) |
| 2 | 6 | Candidate B winning (A<B) |
| 4 | 4 | Equal votes (A=B) |
| 0 | 0 | Equal votes (A=B) |

## Files

- `voting_machine.ms14` — the Multisim circuit file (requires **NI Multisim 14.x** or compatible to open and simulate)
- `project.jpeg` — schematic screenshot
- `DLD_OEL.pdf` — full lab report (objective, methodology, components, test cases, discussion, conclusion)

## Limitations / possible future enhancements

- Only counts 0–9 per candidate (one BCD digit) — a second digit stage would be needed to count beyond 9
- No switch debouncing — a single button press can register multiple counts due to mechanical bounce
- No reset control to clear vote counts before a new session
- No lock/enable mechanism to prevent repeated or unauthorized voting
- Currently supports exactly two candidates; a third would require expanding the counting and comparison logic

## Author

Mohsin Muneer — BS Cyber Security, Dept. of Telecommunication Engineering, Mehran University of Engineering & Technology (MUET), Jamshoro
