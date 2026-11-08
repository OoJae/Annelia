# Track 1 — Legacy Well Log Digitisation · Team Annelia

We turn 18 images of old paper well logs into numbers. The notebook finds the **GR, RT, RHOB and NPHI** curves on each page, reads them at the 2,508 requested depths, and saves the results in `predictions.csv`. It also saves every page as a complete digital log, as CSV and as LAS files.

Everything is in one notebook, `solution.ipynb`. Running it from top to bottom recreates every result in about 3 minutes, with no manual steps, no GPU and no API key.

## How to run it

### 1. Check your Python

You need **Python 3.10 or newer**. We tested 3.10 and 3.12, and both gave an identical `predictions.csv`.

```bash
python3 --version
```

### 2. Put the data where the notebook can find it

The notebook needs the organisers' `data/track_1` folder. The simplest way is to place the organisers' repository next to this one:

```
any-folder/
├── <this repository>/           ← our team repository
│   └── submission/solution.ipynb
└── nape-aice-2026-hackathon/    ← the organisers' repository
    └── data/track_1/
```

If the data is somewhere else, tell the notebook where before you run it:

```bash
export NAPE_T1_DATA=/path/to/data/track_1      # Windows: set NAPE_T1_DATA=C:\path\to\data\track_1
```

The notebook also looks in `data/track_1` inside or next to the `submission/` folder.

### 3. Install the packages

From the top folder of this repository:

```bash
cd submission
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 4. Run the notebook

Open `solution.ipynb` in Jupyter or VS Code and choose **Restart & Run All**, or run it from the terminal:

```bash
jupyter nbconvert --to notebook --execute solution.ipynb --output solution.ipynb
```

The cells run in order, top to bottom. Nothing needs to be edited or typed in.

### 5. Check the results

| What | Where | Made in |
|---|---|---|
| The 2,508 requested readings | `predictions.csv` | Section 8 |
| A full digital log for every page, as CSV | `outputs/curves/<page>.csv` | Section 9.1 |
| The same logs as LAS 2.0 files, with the rock type | `outputs/las/<page>.las` | Section 9.5 |

Section 8 also runs the organisers' format checker (`validate_submission.py`, found in their repository) and prints **PASS**.

## What's in this folder

| File | What it is |
|---|---|
| `solution.ipynb` | The whole workflow, explained step by step |
| `predictions.csv` | Our 2,508 readings: `page_id,well,depth_m,curve,value,confidence,notes` |
| `requirements.txt` | The Python packages needed, with minimum versions |
| `header_readings.json` | The LLM's saved readings of each page header, so re-runs need no API key |
| `log_questions.json` | Five saved example questions and answers about the logs (section 9.4) |
| `outputs/` | Created when the notebook runs; not stored in the repository |

## How it works

| Step | What we do | What we found |
|---|---|---|
| 1. Data exploration | Look at the page list, the requested depths and the images | 18 pages from 9 wells, all 1700 × 2400 px with the same layout. Some pages have specks, a scratch, faded ink and a stamp. |
| 2. Pre-processing | Convert to brightness, even out the paper, straighten the page | The real pages are already straight and evenly lit. On a simulated bad scan (1.5° tilt, shadow, yellowing), the tilt is found to within 0.1° and the shadow is removed. |
| 3. Layout detection | Find the thick dark frame lines. The plot is the biggest gap between them; the tracks are the boxes holding coloured ink. | The same frame and four tracks on all 18 pages |
| 4. Calibration | **Depth:** a straight-line conversion from the plot's top and bottom depths. **Values:** an LLM reads each track's printed scale, and every answer is checked against the registry and the grid. | The grid lines are evenly spaced (97.9 ± 0.4 px), so depth is linear. The LLM's scales passed every check on all 18 pages. |
| 5. Curve extraction | Keep only the track's curve colour, delete specks under 15 px, and follow the curve down the page row by row | The curves are the only coloured ink, so paper, grid, text, specks and the scratch are all removed |
| 6. Reading the targets | Depth → pixel row → curve position → value, with a confidence score | All 2,508 targets read |
| 7. Quality control | Draw the readings on the images, check the value ranges, and test on curves with known values | No impossible values. Average error 0.14–0.21% of the track width on the known curves. |
| 8. Save and validate | Write `predictions.csv` and run the organisers' format check | PASS |
| 9. Using the data | Full logs as CSV and LAS, a rock type at every depth, a crossplot, and plain-language questions | The known Volve sequence appears: chalk, a hot shale band, then reservoir sandstone |

## Confidence and notes

Every reading starts at 0.95 and loses confidence when it is harder to read. The `notes` column says why.

| Situation | Confidence |
|---|---|
| Thin, single line at that depth | 0.95 |
| Wide ink (a steep or wiggly curve) | lowered according to the width |
| The curve crosses that depth more than once | −0.3 |
| No ink exactly there, so a nearby row (up to 5 px away) was used | lowered according to the distance |
| Curve on the track edge (the true value is past the printed scale) | at most 0.30, and the value is the scale limit |

Confidence is a readability score from hand-set rules. It ranks readings from most to least reliable, but 0.8 does not mean an 80% chance of being right.

## Accuracy

The organisers' answers are hidden, so we made our own test. We erased the real curves from a clean page and a difficult page, drew curves with values we chose ourselves (same colours, same pen width, a light blur like a scanner), and ran the same extraction. The average error was **0.14–0.21% of the track width**, less than one pixel: about ±0.3 API for GR, ±2% of the value for RT, ±0.002 g/cm³ for RHOB and ±0.001 for NPHI.

## How we use the LLM

The LLM never reads or invents a curve value: every value comes from the pixels. It has two small jobs:

1. **Reading the page headers (section 4.2).** It reads the well name, depth interval, and each track's scale and unit from the header strip, the only part of the page we send. Each answer is checked against the page registry and the grid lines before use; a page that failed would use our hand-read scales instead. All 18 pages passed.
2. **Answering questions about the logs (section 9.4).** It turns a question such as *"What is the gamma ray at 2850 m in well F-1?"* into a call to one of our lookup tools, then writes the answer from the result. We check that every number in the answer comes from the question or a tool result, and that the lookup used the well that was asked about.

- **Model:** `anthropic/claude-haiku-5.5` through OpenRouter, using the organisers' API key. Reading all 18 headers took 30,766 tokens and 89 s and cost $0.0073. The five example questions cost about $0.003.
- **Not needed to re-run:** the answers are saved in `header_readings.json` and `log_questions.json`, and the notebook uses those files.
- **To ask again:** set `REFRESH_HEADERS = True` (section 4.2) or `REFRESH_QUESTIONS = True` (section 9.4), and provide a key, either as the environment variable `OPENROUTER_API_KEY` or as `OPENROUTER_API_KEY=...` in a `.env` file in this folder. `ask("...")` in section 9.4 asks a new question. The key is never printed or saved, and `.env` is never committed.

## Assumptions

| We assume | How we checked it |
|---|---|
| Depth changes evenly down the page, from the registry's top depth to its bottom depth | The grid lines are evenly spaced (97.9 ± 0.4 px) on all 18 pages, and each page title repeats the registry's depth interval |
| The page registry is correct (well, depth interval, curves) | It matches the page titles and the LLM's header readings on every page. There is nothing else to check it against. |
| The curves are the only coloured ink; everything else is grey | Strongly coloured pixels form four tight colour groups, one per curve |
| Each track holds one curve, in one colour | The notebook stops if the number of tracks it finds differs from the registry's list of curves |
| The frame is drawn in dark lines and the grid in light grey | The same frame and four tracks are found on all 18 pages |
| Each scale is linear or logarithmic and runs from the track's left edge to its right edge | Checked against the grid: log grid lines must land on 1, 2 or 5 × 10ⁿ |
| The page is tilted by at most 2° and is otherwise flat | The tilt search covers ±2°. All 18 pages measure 0.0°. |

## Limitations and when it could fail

- **Values off the printed scale.** 35 readings sit on a track edge, mostly GR above 180 API in the hot shale of wells F-1, F-1 A and F-1 B. The true value isn't on the page, so we give the scale limit, confidence ≤ 0.30 and a note.
- **Steep or wiggly curves.** On a steep curve, one pixel row cuts through a long stretch of ink, and we take its middle. 898 readings (36%) carry the note "steep or wiggly curve" (ink wider than 8 px; a normal row is about 6 px). A smudge of the same colour touching the curve would get the same note.
- **Curves that double back.** When a row crosses the curve more than once (95 readings), we follow the piece nearest the row above. That could be the wrong piece, so these readings lose 0.3 confidence.
- **Fast swings.** Where a curve swings back and forth faster than the pixel rows (mainly the shallow page 08_01), readings are uncertain and get low confidence.
- **Confidence is not a probability.** It comes from hand-set rules. 187 readings (7%) score below 0.5.
- **The accuracy figure comes from our own smooth test curves** on two pages. Real curves are wigglier, so the real error is probably larger, especially on flagged readings.
- **Not tested on real damaged scans.** All 18 pages are clean computer renders: each title says "LAS-derived field copy". The clean-up was only tested on a simulated bad scan, where a 1.5° tilt was measured as 1.4°; the 0.1° left over shifts the top and bottom of the plot by about 2 px. Curled, warped or stretched paper is not corrected and would break the even-depth assumption.
- **Colour is needed.** A black-and-white photocopy, or two curves sharing one track (common on real logs), would need a different method.
- **Header layout.** A log with a very different header layout may need the LLM's prompt adjusted.
- **Rock types are interpretations** from four curves and hand-set rules, not checked against rock samples (cores or cuttings). Hot shale and bad hole are only recognised because a curve is pinned at its scale limit.
- **The LLM's answers in section 9.4** are checked for untraceable numbers and wrong wells, but those checks can't catch every mistake.

## Tools and attribution

- Python with NumPy, pandas, SciPy, Pillow, Matplotlib, lasio (LAS export) and Jupyter. The only external service is the OpenRouter LLM described above; its answers are saved, so re-running the notebook doesn't need it.
- Every value comes from the supplied images; the public Volve LAS files were not used.
- AI coding assistance (Claude) was used during development, as the competition rules permit.
- Data: curated from Equinor's publicly released **Volve Field dataset**, used under the Volve data licence. Equinor and the Volve licence partners retain their rights in the source material.
