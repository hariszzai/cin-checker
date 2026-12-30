# CIN & LLPIN Checker

A single web page where anyone can paste a list of CINs (Corporate Identity
Numbers) and LLPINs, one per line, and get back for each one:

- **Valid or not** — and if not, exactly what is wrong (every problem found,
  not just the first one)
- **Company or LLP**
- **Listed or unlisted**
- **State** of the registered office
- **Year of incorporation**
- **Company type** (private, public, one-person, Section 8, government, …)

Built as a take-home project for FileSure, designed as if it were going live
on filesure.in for CAs, lawyers and business owners.

## How to run it

There is no build step and no backend. Open `index.html` in any browser, or
serve the folder with any static host.

## How to deploy (free)

**GitHub Pages**
1. Push this folder to a public GitHub repository.
2. In the repo: Settings → Pages → Source: *Deploy from a branch* → `main` / root.
3. The page goes live at `https://<username>.github.io/<repo>/`.

**Vercel / Netlify**
1. Import the GitHub repository.
2. Framework preset: *Other* / no build command, output directory: root.
3. Deploy. Every push redeploys automatically.

## How it works

Everything runs in the browser in one `index.html` (inline CSS and JS), so
nothing a visitor pastes ever leaves their device — a deliberate choice for a
tool aimed at professionals pasting client numbers.

A CIN is 21 characters in six blocks:

| Characters | Block | Meaning |
|---|---|---|
| 1 | Listing | `L` listed, `U` unlisted |
| 2–6 | Industry | 5-digit NIC code of the main business activity |
| 7–8 | State | State of the registered office (`MH`, `DL`, `KA`, …) |
| 9–12 | Year | Year of incorporation |
| 13–15 | Type | `PTC` private, `PLC` public, `OPC` one-person, `NPL` Section 8, `GOI`/`SGC` government, `FTC` foreign subsidiary, `FLC`, `ULL`/`ULT`, `GAP`/`GAT` |
| 16–21 | Registration | 6-digit ROC registration number |

An LLPIN (`AAA-1234`) is three letters, a hyphen and four digits. It encodes
no state, year or type, so for LLPs the page confirms the format and says so
plainly instead of inventing details.

### Decisions worth noting

- **All errors, not the first error.** A number with a bad state code *and* a
  future year reports both, so the user fixes it in one pass.
- **Errors vs warnings.** Impossible things are errors (`L` + `OPC`, a future
  year, an unknown state code). Possible-but-unusual things are warnings
  (`L` + `PTC` — the company may have converted; an OPC year before 2013 —
  OPCs came with the Companies Act, 2013, so it may have converted later).
  A number with only warnings still counts as valid, labelled as such.
- **Forgiving input, honest about it.** Lowercase, spaces, a missing LLPIN
  hyphen and a trailing `/LLP` are cleaned up, and each cleanup is shown on
  the result card so the user can see what changed.
- **Placeholder detection.** `00000` industry codes and `000000` registration
  numbers are flagged — they are what people type into sample forms.
- **Old state codes accepted** (`OR` for Odisha, `UA` for Uttarakhand,
  `TS` for Telangana), because old CINs still carry them.
- **Empty, wrong and very long input** each get a clear state: a prompt when
  empty, per-line problems when wrong, and a 1,000-line cap with a plain
  message when very long. Duplicate lines in a list are flagged.
- **Extras for real use:** summary counts, a visual breakdown of each number
  into its blocks (bad blocks highlighted), copy-summary and CSV download.
- **Accessible and responsive:** labelled input, live-region summary, visible
  focus, keyboard shortcut (Ctrl/Cmd + Enter to check), works on a phone.

## Limitations

- This is a **format check and decoder, not a live MCA lookup**. A
  well-formed CIN is not proof the company exists, is active, or that the
  decoded details are still current (companies convert type, shift state and
  change activity after incorporation). The page says this on screen.
- The industry (NIC) code is shown but not translated into an industry name;
  the full NIC table is large and the code reflects activity at
  incorporation, which may have changed.
- State and type code tables cover the codes in use on issued CINs; MCA has
  not published an official CIN specification, so a rare code could be
  reported as unrecognised.

## Test cases

The sample list on the page covers most of these; the logic was also run
headlessly against the table below.

| Input | Expected |
|---|---|
| `L17110MH1973PLC019786` | Valid — listed public company, Maharashtra, 1973 |
| `U62013MH2023PTC411571` | Valid — unlisted private company, Maharashtra, 2023 (FileSure's own CIN) |
| `AAA-1234` | Valid LLP; state/year not encoded |
| `u72900ka2015ptc123456` | Valid after uppercase cleanup, note shown |
| `BBB1234/LLP` | Valid LLP after hyphen + suffix cleanup, notes shown |
| `U62013MH2023PTC41157` | Invalid — 20 characters, one short |
| `U62013XX2023PTC411571` | Invalid — `XX` is not a state code |
| `U62013MH2099PTC411571` | Invalid — year in the future |
| `U62013XX2099PTC411571` | Invalid — both state and year problems reported |
| `L62013MH2023OPC411571` | Invalid — listed + one-person company is impossible |
| `L62013MH2023PTC411571` | Valid with warning — listed but private type |
| `U62013MH2010OPC411571` | Valid with warning — OPC before the 2013 Act |
| `X62013MH2023PTC411571` | Invalid — first character must be L or U |
| `U6201AMH2023PTC411571` | Invalid — industry code must be digits |
| `U62013MH2023XYZ411571` | Invalid — `XYZ` is not a company type code |
| `U62013MH2023PTC000000` | Invalid — placeholder registration number |
| `AA-1234` | Invalid LLPIN — needs 3 letters |
| `AAA-123` | Invalid LLPIN — needs 4 digits |

## Project structure

```
index.html      the whole app (markup, styles, logic)
README.md       this file
ai-chats/       exported AI chat transcripts for this task (see its README)
.gitignore
```
