# CITS4407 Assignment 2 — Data Cleaning & Analysis
**Open Source Tools and Scripting, Semester 1 2026**

This project implements a two-stage data pipeline for trending YouTube video
statistics collected between 2008 and 2018. It consists of two Bash scripts:
`clean` and `analyse`, built using standard Unix tools including `awk`, `head`,
and `tail`.

---

## Project Structure

| File | Description |
|------|-------------|
| `clean` | Validates and cleans `trending_videos_unclean.csv`, produces `trending_videos_clean.csv` |
| `analyse` | Reads the cleaned CSV and prints five statistical summaries to stdout |
| `README.md` | This file |
| `prompts.pdf` | Log of AI prompts used during development |
| `git_backup/` | Copy of the `.git` folder containing full version history |

---

## Dataset

The input data is based on the Trending YouTube Video Statistics dataset from
Kaggle. Each row represents a trending video and contains 7 columns:

| Column | Description |
|--------|-------------|
| `video_id` | Unique ID of the trending video |
| `publish_date` | Date and time the video was published |
| `views` | Total number of views |
| `likes` | Total number of likes |
| `dislikes` | Total number of dislikes |
| `comments_disabled` | Whether comments are disabled |
| `ratings_disabled` | Whether ratings are disabled (removed during cleaning) |

---

## Usage

### Prerequisites
Make scripts executable before running:
```bash
chmod +x clean analyse
```

### Step 1 — Clean the data
```bash
./clean trending_videos_unclean.csv
```
Produces `trending_videos_clean.csv` in the current directory.

### Step 2 — Analyse the cleaned data
```bash
./analyse trending_videos_clean.csv
```
Prints results to standard output.

---

## clean — Error Checks

The script performs the following checks before cleaning, in order:

| # | Condition | Error Message |
|---|-----------|---------------|
| 1 | No argument supplied | `ERROR: No input CSV file provided` |
| 2 | File does not exist | `ERROR: Input file not found in the current directory` |
| 3 | File does not have `.csv` extension | `ERROR: Input file expected in a CSV format` |
| 4 | File is empty | `ERROR: Empty file provided` |
| 5 | Header does not have exactly 7 fields | `ERROR: Expected 7 columns in the header` |

---

## clean — Data Cleaning Steps

The following cleaning operations are applied to the data rows in a single
`awk` pass:

1. **Wrong field count** — rows where the number of fields is not 7 are dropped.
2. **Empty fields** — rows containing any empty or whitespace-only field are
   dropped, including rows missing a `video_id`. *(Clarification 1, 13 May 2026)*
3. **Zero engagement** — rows where `likes` or `dislikes` equal zero are dropped.
4. **Date cleaning** — the time portion is stripped from `publish_date`.
   e.g. `2009-09-18T15:36:33.000Z` → `2009-09-18`
5. **Deduplication** — duplicate rows are removed; the first occurrence is kept.
6. **Column removal** — the `ratings_disabled` column is excluded from output.

---

## analyse — Output Format

Most frequent video, ID: <id>
Mean number of views: <float, 2 decimal places>
Max dislikes video, ID: <id>
Highest engagement rate video, ID: <id>, dated: <date>
Least sentiment rate video, ID: <id>, dated: <date>

### Sample Output

Most frequent video, ID: id4667
Mean number of views: 2355595.97
Max dislikes video, ID: id2798
Highest engagement rate video, ID: id2282, dated: 2018-01-04
Least sentiment rate video, ID: id2219, dated: 2017-12-13

### Formulae

| Metric | Formula |
|--------|---------|
| Engagement rate | `(likes + dislikes) / views` |
| Net sentiment rate | `(likes − dislikes) / views` |

Ties are handled by printing one line per tied entry.

---

## Dependencies

Both scripts rely only on standard tools available in the CITS4407 class
Docker image (Ubuntu):

| Tool | Purpose |
|------|---------|
| `bash` | Script interpreter |
| `awk` | Field processing, arithmetic, and aggregation |
| `head` | Reading the header row |
| `tail` | Skipping the header row during processing |

No external packages are required and no temporary files are created.

---

## Testing

Scripts were tested inside the CITS4407 class Docker image using:
```bash
docker run -it --mount type=bind,source="<project_path>",target=/home/stud/perm mjw263/cits4407_2024:v1
```

All five error cases and the full cleaning and analysis pipeline were verified
against the provided sample output.

---

## Notes

- Run scripts from the same directory as the input CSV file.
- The `.gitignore` excludes all `.csv` and `.pdf` files from version control.
- `prompts.pdf` is not tracked by Git but is included in the submission zip.