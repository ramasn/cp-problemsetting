# Competitive Programming Problem Archive

A curated archive of competitive programming problems and editorials I have authored across programming contests. Currently covering **FindIT! 2024–2026** (**15 problems**, **30 PDFs**), with room to expand as future contest sets are added.

[![Google Drive Mirror](https://img.shields.io/badge/Google%20Drive-Public%20Archive-4285F4?logo=googledrive&logoColor=white)](https://drive.google.com/drive/folders/1LZ2fu9ev7ct-GZVIPDEDpnyqSk-sWg9p?usp=sharing)
![Focus](https://img.shields.io/badge/Focus-Math%20%7C%20Combinatorics%20%7C%20Game%20Theory%20%7C%20Ad%20Hoc%20%7C%20DP-informational)

> **Public Mirror:** Every problem statement and editorial in this repository is also available on **[Google Drive](https://drive.google.com/drive/folders/1LZ2fu9ev7ct-GZVIPDEDpnyqSk-sWg9p?usp=sharing)**.

---

## About the Author & Style

I am **Rama Sulaiman Nurcahyo**, a competitive programming problem setter with a preference for problems that have sharp observation. Recurring themes across this collection include:

- **Mathematics & Number Theory** (floor sums, modular arithmetic, closed-form identities, linear algebra)
- **Combinatorics & Probability** (generating functions, Prüfer sequences, inclusion-exclusion, linearity of expectation)
- **Game Theory** (Sprague–Grundy theorem and impartial game reductions)
- **Dynamic Programming & Recurrences** (counting DP, matrix exponentiation, bit/rank constructions)
- **Ad Hoc & Structural Observations** (binary search reductions, line sweep, exact binary arithmetic, bipartite matching)

---

## Featured Top Picks

If you only have time to read or solve a few problems from this archive, start here:

### 1. Oddly Packed Marbles — *FindIT! 2026 Preliminary*
Count the ways to nest N labeled bags and place M labeled marbles so that every bag contains an odd total number of marbles (counting nested bags). A clean parity reduction decouples the tree structure from direct contents, opening the door to Cayley's theorem, Prüfer sequences, and a bivariate exponential generating function.

- **Problem:** [Repo PDF](FIND%20IT%202026/Preliminary/Problem/Oddly_Packed_Marbles.pdf) · [Google Drive](https://drive.google.com/file/d/1SgO_oEJmJBhIYtnOUrDKUi5Vm2Ug0BNE/view?usp=sharing)
- **Editorial:** [Repo PDF](FIND%20IT%202026/Preliminary/Solution/Oddly_Packed_Marbles_%28Editorial%29.pdf) · [Google Drive](https://drive.google.com/file/d/10QLvRGjB7slnPsno2D4djsPt3_q7YQBC/view?usp=drive_link)

### 2. Finding RPG — *FindIT! 2026 Final*
Compute total damage dealt up to second T  when automatic attacks occur every P seconds against periodic vulnerability intervals [iQ, iQ + L], and every miss permanently stacks +1 ATK. While the easy version lcm(P, Q) \in {P, Q} resolves in O(1), the general version rewrites hit indicators via floor differences and evaluates simultaneous Euclidean floor-sum recursions modulo 998244353 in O(log(P, Q)) per test case.

- **Problem:** [Repo PDF](FIND%20IT%202026/Final/Problem/Finding_RPG.pdf) · [Google Drive](https://drive.google.com/file/d/10SC2SGoLq4NWrfrLB1jAi8Ag7anz149s/view?usp=drive_link)
- **Editorial:** [Repo PDF](FIND%20IT%202026/Final/Solution/Finding_RPG_%28Editorial%29.pdf) · [Google Drive](https://drive.google.com/file/d/1miDOUW0_qipEIvz9IWIZ3B7iNd4sX-z6/view?usp=drive_link)

### 3. Finding Lamp States — *FindIT! 2025 Final*
Given N lamps with K known initial states and a remote that only reports and toggles the current count X of lit lamps, find the expected number of flips to turn every lamp off. Deriving a closed-form flip count per lamp turns the process into an application of linearity of expectation and binomial variance—running in O(K) time and O(1) auxiliary memory modulo 10^9 + 7.

- **Problem:** [Repo PDF](FIND%20IT%202025/Final/Problem/Finding_Lamp_States.pdf) · [Google Drive](https://drive.google.com/file/d/14M_vSxKPiQyI3XWeCsL3kto4YuQcIQGl/view?usp=drive_link)
- **Editorial:** [Repo PDF](FIND%20IT%202025/Final/Solution/Finding_Lamp_States_%28Editorial%29.pdf) · [Google Drive](https://drive.google.com/file/d/1liHJ7myagj7avCaJytEjdiuvZz3wmSWS/view?usp=link)

### 4. Finding Candies — *FindIT! 2024 Final*
Among N contestants with only M leaked scores, determine how many distinct counts X of contestants could have scored strictly higher than Vini given that she received the fewest candies. Characterizing the score ordering that minimizes a contestant's candy formula turns feasibility into interval unions solved via line sweep in O(M log M).

- **Problem:** [Repo PDF](FIND%20IT%202024/Final/Problem/Finding_Candies.pdf) · [Google Drive](https://drive.google.com/file/d/1k94DqXeUdYmMu46e0APSwhQlpzzK8PoK/view?usp=drive_link)
- **Editorial:** [Repo PDF](FIND%20IT%202024/Final/Editorial/Finding_Candies_%28Editorial%29.pdf) · [Google Drive](https://drive.google.com/file/d/1ww0oISi8gwGJGFZWlMgqIhYc8BOYrnbp/view?usp=drive_link)

---

## Contests Included

### FindIT! (*Future Innovation and Discovery Information Technology*)
**[FindIT!](https://find-it.id/)** is an annual national IT event and competition organized by **[KMTETI FT UGM](https://kmteti.org/event/findit)** (Department of Electrical and Information Engineering, Faculty of Engineering, Universitas Gadjah Mada, Yogyakarta, Indonesia). Its competition lineup spans algorithmic tracks such as **Competitive Programming** (online preliminary round, on-site final round at DTETI FT UGM) alongside Informatics Competition, CTF, Data Analytics, UX Competition, and Hackathon.

| Contest / Edition | Rounds Archived | Problems | Notes |
| --- | --- | :---: | --- |
| **FindIT! 2024** | Preliminary, Final | 4 | Editorial folder named `Editorial/` |
| **FindIT! 2025** | Preliminary, Final | 5 | Editorial folder named `Solution/` |
| **FindIT! 2026** | Preliminary, Final | 6 | Editorial folder named `Solution/`; 1 problem co-credited (see index) |

---

## Full Problem Index

### FindIT! 2026

| Round | Problem | Primary Topics & Key Technique | Complexity | Limits | Files |
| --- | --- | --- | --- | --- | --- |
| Preliminary | Finding Money | Probability, Combinatorics (Hockey-stick identity) | O(sum N log(sum N)) | 2 s / 256 MB | [Problem](FIND%20IT%202026/Preliminary/Problem/Finding_Money.pdf) · [Editorial](FIND%20IT%202026/Preliminary/Solution/Finding_Money_%28Editorial%29.pdf) |
| Preliminary | **Oddly Packed Marbles** ⭐ | Combinatorics, Prüfer sequences, Bivariate EGF | O(N log(max(N, M))) or O(N) | 4 s / 512 MB | [Problem](FIND%20IT%202026/Preliminary/Problem/Oddly_Packed_Marbles.pdf) · [Editorial](FIND%20IT%202026/Preliminary/Solution/Oddly_Packed_Marbles_%28Editorial%29.pdf) |
| Final | Finding Container Radiation | Binary Search, König's theorem, Hopcroft–Karp | O(N log N + N sqrt{N} log N) | 1.5 s / 256 MB | [Problem](FIND%20IT%202026/Final/Problem/Finding_Container_Radiation.pdf) · [Editorial](FIND%20IT%202026/Final/Solution/Finding_Container_Radiation_%28Editorial%29.pdf) |
| Final | Finding Free Nutritious Meals | Greedy, Math, Exact binary comparison | O(N log N + N log(max A_i)) | 4 s / 256 MB | [Problem](FIND%20IT%202026/Final/Problem/Finding_Free_Nutritious_Meals.pdf) · [Editorial](FIND%20IT%202026/Final/Solution/Finding_Free_Nutritious_Meals_%28Editorial%29.pdf) |
| Final | Finding the Original Message\* | Linear Algebra mod 2, Freshman's Dream | O(N log(min(N, K))) | 2 s / 256 MB | [Problem](FIND%20IT%202026/Final/Problem/Finding_the_Original_Message.pdf) · [Editorial](FIND%20IT%202026/Final/Solution/Finding_the_Original_Message_%28Editorial%29%29.pdf) |
| Final | **Finding RPG** ⭐ | Number Theory, Euclidean Floor Sum recursion | O(log(max(P, Q))) | 2 s / 256 MB | [Problem](FIND%20IT%202026/Final/Problem/Finding_RPG.pdf) · [Editorial](FIND%20IT%202026/Final/Solution/Finding_RPG_%28Editorial%29.pdf) |

*\*Problem authored by **Daniel Anantadhirya Adyawisesa Linan**; solution by **Rama Sulaiman Nurcahyo**.*

### FindIT! 2025
[Preliminary - TLX](https://tlx.toki.id/problems/find-it-2025-cp-penyisihan)  
[Final - TLX](https://tlx.toki.id/problems/find-it-2025-cp-final)

| Round | Problem | Primary Topics & Key Technique | Complexity | Limits | Files |
| --- | --- | --- | --- | --- | --- |
| Preliminary | Finding Cuts | Math, Prefix sums, Balanced BST (`std::set`) | O(N log N) | 1 s / 128 MB | [Problem](FIND%20IT%202025/Preliminary/Problem/Finding_Cuts.pdf) · [Editorial](FIND%20IT%202025/Preliminary/Solution/Finding_Cuts_%28Editorial%29.pdf) |
| Preliminary | Finding Knights | Combinatorics, DP, Inclusion–exclusion | O(N + M + K^2) | 1 s / 128 MB | [Problem](FIND%20IT%202025/Preliminary/Problem/Finding_Knights.pdf) · [Editorial](FIND%20IT%202025/Preliminary/Solution/Finding_Knights_%28Editorial%29.pdf) |
| Final | Finding Paintings | Combinatorics, Casework, Binary exponentiation | O(log N + log M) | 1 s / 128 MB | [Problem](FIND%20IT%202025/Final/Problem/Finding_Paintings.pdf) · [Editorial](FIND%20IT%202025/Final/Solution/Finding_Paintings_%28Editorial%29%29.pdf) |
| Final | Finding the Last One | Game Theory (Sprague–Grundy), SPF sieve | O(N log A) | 1 s / 128 MB | [Problem](FIND%20IT%202025/Final/Problem/Finding_the_Last_One.pdf) · [Editorial](FIND%20IT%202025/Final/Solution/Finding_the_Last_One_%28Editorial%29.pdf) |
| Final | **Finding Lamp States** ⭐ | Probability, Linearity of expectation, Variance | O(K) | 1 s / 128 MB | [Problem](FIND%20IT%202025/Final/Problem/Finding_Lamp_States.pdf) · [Editorial](FIND%20IT%202025/Final/Solution/Finding_Lamp_States_%28Editorial%29.pdf) |

### FindIT! 2024
[Preliminary - TLX](https://tlx.toki.id/problems/find-it-2024-cp-penyisihan)  
[Final - TLX](https://tlx.toki.id/problems/find-it-2024-cp-final)

| Round | Problem | Primary Topics & Key Technique | Complexity | Limits | Files |
| --- | --- | --- | --- | --- | --- |
| Preliminary | Finding Tiles | DP, Linear recurrence, Matrix exponentiation | O(log N) | 1 s / 128 MB | [Problem](FIND%20IT%202024/Preliminary/Problem/Finding_Tiles.pdf) · [Editorial](FIND%20IT%202024/Preliminary/Editorial/Finding_Tiles_%28Editorial%29.pdf) |
| Final | Finding Squares | Combinatorics, Closed-form summation | O(1) | 1 s / 64 MB | [Problem](FIND%20IT%202024/Final/Problem/Finding_Squares.pdf) · [Editorial](FIND%20IT%202024/Final/Editorial/Finding_Squares_%28Editorial%29.pdf) |
| Final | Finding Characters | DP (Pascal's triangle), Lexicographical ranking | O(log K) | 1 s / 128 MB | [Problem](FIND%20IT%202024/Final/Problem/Finding_Characters.pdf) · [Editorial](FIND%20IT%202024/Final/Editorial/Finding_Characters_%28Editorial%29.pdf) |
| Final | **Finding Candies** ⭐ | Math, Ad Hoc, Casework, Line sweep | O(M log M) | 1 s / 64 MB | [Problem](FIND%20IT%202024/Final/Problem/Finding_Candies.pdf) · [Editorial](FIND%20IT%202024/Final/Editorial/Finding_Candies_%28Editorial%29.pdf) |

---

## Repository Structure

This repository is organized by contest/event, then by round, separating problem statements from editorials. Future problem sets from other contests will follow the same convention (`<Contest Name YYYY>/<Round>/Problem/` and `Solution/` or `Editorial/`).

```text
.
├── FIND IT 2024/
│   ├── Preliminary/
│   │   ├── Problem/
│   │   └── Editorial/
│   └── Final/
│       ├── Problem/
│       └── Editorial/
├── FIND IT 2025/
│   ├── Preliminary/
│   │   ├── Problem/
│   │   └── Solution/
│   └── Final/
│       ├── Problem/
│       └── Solution/
├── FIND IT 2026/
│   ├── Preliminary/
│   │   ├── Problem/
│   │   └── Solution/
│   └── Final/
│       ├── Problem/
│       └── Solution/
└── README.md
```

---

## Future Additions

This archive is **not limited to FindIT!**. Any future competitive programming or math-adjacent problems I author for other contests, workshops, or internal selections will be added under their own top-level folder and indexed above.

---

## Usage & Attribution

Feel free to use these problems and editorials for personal practice, study groups, or coaching. If you reuse or adapt any problem publicly, please credit the respective author listed on the PDF (and the host event, e.g., FindIT! — KMTETI FT UGM). If you spot a typo or an alternative solution worth sharing, feel free to open an issue or pull request.
