# Universal Data Scraper / Reader — Architecture Note (v1.0 Snapshot)

**Date:** November 29, 2026  
**Target:** Pick back up tomorrow afternoon (~21-hour sprint)

---

## 1. Core Boundary: Cleaner vs. Scraper / Reader
* **Keep them separate:** Do **not** merge the CSV cleaner/sanitizer into the scraper/reader—combining both adds too much code and complexity.
* **Inputs are already organized:** This flow assumes target data/files are already structured or organized for extraction (not a full re-cleaning pass on messy raw CSVs). If a source isn't worth cleaning, skip it rather than rebuilding cleaning logic.
* **Custom flow control:** The specific extraction function follows the exact step-by-step flow dictated for the target and categories.

---

## 2. Two-Output Pipeline Flow
1. **Find & Verify:** Identify the target source and confirm it matches what is being searched and the requested categories.
2. **Fetch & Save Raw Source (Output #1):** Download/copy or read the source and save a local snapshot file first (so extraction can be rerun or adjusted without re-fetching).
3. **Read & Extract:** Run the appropriate reader/extractor over the saved source to pull out only the target data/categories.
4. **Save Extracted Data (Output #2):** Write the extracted results into a separate output file.

---

## 3. Readers & Routing Notes
* **Format-specific readers:**
  * **CSV reader (`csv` module):** Reads rows/cells directly from organized CSV files without running sanitizer/bucketing rules.
  * **HTML reader (e.g., `BeautifulSoup` / `html.parser`):** Parses HTML structure (tags, tables, links, text) to extract requested items.
* **Imports & `or` usage:** Put module imports cleanly on their own lines at the top of the file—do **not** use `or` inside `import` statements. Use `or` in selection/fallback logic (e.g., choosing between formats or fallback options when routing).


## 4.updated(notes)
# Updated Architecture Notes — Universal Web & CSV Scraper / Reader (v1.1)

Date: December 4, 2026

Status: Architecture Specification (v1.1 Snapshot)

 ## 1. Core Principles & Boundaries

Cleaner vs. Scraper Boundary: Keep the CSV cleaner/sanitizer separate from the scraper/reader. Combining them creates bloated, overly complex code.

Organized/Structured Input Assumption: This pipeline assumes target sources (web pages or CSV files) are already organized or ready for extraction. It does not perform full raw data sanitization/bucketing on unorganized CSV dumps.

Scope Definition: High-efficiency, targeted tool specifically built for Web Pages (HTML) and Structured CSV files.

## 2. Updated 5-Stage Architecture Flow

Stage 1: Imports & Path Setup

Setup clean module imports (csv, numbers, pathlib, urllib.parse, bs4, requests).

Use pathlib.Path objects to manage file paths, target output directories, raw snapshot storage, and final result output files across platforms.

Stage 2: Input / Source Routing

Web Path: Fetch target pages using requests, parse markup using bs4.BeautifulSoup, and resolve relative links with urllib.parse.urljoin.

CSV Path: Open structured .csv files via csv.reader / csv.DictReader to inspect or read rows directly without triggering raw sanitization passes.

Stage 3: Verification & Category Checks

Run lightweight category verifiers (is_number_or_id, is_email, is_name, is_phone) over candidate source text/data.

Confirm that the source page/file contains target required categories before committing to full extraction.

Stage 4: Extraction & Categorization (Middle Pipeline Step)

Read the saved raw snapshot/source file.

Pull out only the specific target values/records using category-based matching logic.

Sort/map extracted items into target schema buckets (id, email, name, phone, unverified).

Stage 5: Two-Stage Output System

Output #1 (Raw Snapshot File): Save the raw fetched web page or raw file copy to disk immediately upon passing verification. Allows re-running extraction without re-fetching.

Output #2 (Categorized Extracted File): Write the extracted, categorized records from Stage 4 into the final clean output file.

## 3. Step-by-Step Execution Sequence

Resolve Paths & Target Inputs: Initialize Path locations for raw snapshots and final categorized outputs.

Acquire & Inspect Source: Fetch web page (and extract candidate <a> links) or open CSV file with csv.reader.

Verify: Perform category verification checks on candidate content to confirm matching content exists.

Save Output #1: Write raw snapshot to disk.

Extract & Categorize: Read from Output #1 snapshot, apply category extraction, and group into data buckets.

Save Output #2: Export bucketed extracted results into the final output CSV/file cleanly.