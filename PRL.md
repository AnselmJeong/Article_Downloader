

## **Project: BibTeX-based Open Access PDF Downloader (Unpaywall API)**

## Version 1.0

------

# **1. Overview**

This project aims to build a **command-line Python application** that automatically downloads **Open Access (OA) PDFs** for academic articles listed in a given **BibTeX (.bib) file**, using the **Unpaywall API**.

The application will:

1. Parse a BibTeX file
2. Extract DOIs
3. Query the Unpaywall API for OA PDF links
4. Automatically download accessible PDFs
5. Save them into a designated directory (`./article_downloaded/`)
6. Log unavailable or failed cases into a well-structured **HTML report** that includes
   - article metadata (author, year, title)
   - suggested download URLs (if available)

The tool is intended for researchers needing a fast, reproducible, and license-respecting way to gather accessible PDFs without relying on Zotero or platform-specific tools.

------

# **2. Goals (Project Objectives)**

### **Primary Goals**

- Provide a simple, robust **CLI tool** for automated OA PDF downloading.
- Ensure compatibility with standard BibTeX files exported from Zotero, Mendeley, EndNote, etc.
- Use only legal and open APIs (Unpaywall) for OA retrieval.
- Produce a **human-friendly HTML report** for all papers that could not be downloaded.

### **Secondary Goals**

- Improve reproducibility in academic workflows.
- Reduce manual searching and downloading time for researchers with large bibliographies.
- Support batch processing for hundreds or thousands of articles.

------

# **3. Key Features (Functional Requirements)**

## **3.1 Input Handling**

- Accept a single `.bib` file as required argument:

  ```
  python downloader.py references.bib
  ```

- Validate file existence and extension.

- Support UTF-8 encoded BibTeX.

### Required BibTeX fields:

- DOI (preferred)
- Title
- Author
- Year
   → If the DOI is missing, the entry should be included in the **failure report**.

------

## **3.2 Unpaywall API Query**

- For each DOI, send a GET request to:

  ```
  https://api.unpaywall.org/v2/<DOI>?email=<user_email>
  ```

- Parse response fields:

  - `best_oa_location.url_for_pdf`
  - `oa_locations[*].url_for_pdf` (fallback)
  - `is_oa`

- Handle missing or malformed DOIs.

### API failure handling:

- Retry logic (max 3 attempts)
- Graceful degradation (skip after retries)
- Log failures in memory for later report generation

------

## **3.3 PDF Download Logic**

### **Download destination:**

```
./article_downloaded/
```

- Automatically create the directory if missing.

### **Filename format:**

```
<YEAR>_<FIRST_AUTHOR>_<SHORT_TITLE>.pdf
```

- Remove unsafe characters (`/`, `?`, `:`, `"`, etc.)
- Limit filename length to 120 characters.

### **Content validation:**

- Check `Content-Type: application/pdf`
- If response is HTML or error page → classify as failure

------

## **3.4 Failure Report Generation (HTML)**

At the end of the run, generate a file:

```
download_failed_report.html
```

### **For each failed entry, show:**

- Title
- Authors
- Year
- DOI
- Unpaywall landing page URL (always available even when PDF URL is missing)
- Any available OA URLs (url → clickable `<a>`)

### **HTML layout:**

- Table with alternating row colors
- Metadata in readable format
- Timestamp of script execution

### **Sections:**

1. Summary (success count / failure count)
2. Table of failed entries
3. Raw Unpaywall JSON (optional toggle)

------

# **4. Non-Functional Requirements**

## **4.1 Reliability**

- Must process at least **5,000 BibTeX entries** in one batch
- Memory footprint under 200MB
- Automatic retry on temporary network failure

## **4.2 Portability**

- Must run on:
  - macOS
  - Linux
  - Windows (optional but recommended)
- Python version: **3.9+**

## **4.3 Security**

- No login or credential scraping
- No attempts to bypass CAPTCHA or access paywalled PDFs
- Must comply with Unpaywall API usage policy

------

# **5. CLI Specification**

### **Basic command**

```
python downloader.py input.bib
```

### **Optional flags**

| Flag                  | Description                                  |
| --------------------- | -------------------------------------------- |
| `--email <str>`       | Email used for Unpaywall API                 |
| `--output <dir>`      | Change download folder                       |
| `--report <filename>` | Change HTML report filename                  |
| `--verbose`           | Print detailed processing logs               |
| `--dry-run`           | No downloads, only report DOIs and OA status |

### **Examples**

```
python downloader.py myrefs.bib --email my@univ.ac.kr
python downloader.py refs.bib --output pdfs --verbose
python downloader.py refs.bib --dry-run
```

------

# **6. Error Handling Rules**

### ❓ BibTex entry missing DOI

→ Add to report with note: “No DOI found — cannot query Unpaywall.”

### ❓ Unpaywall returns no OA pdf

→ Add link to Unpaywall landing page.

### ❓ API timeout

→ Retry up to 3 times. After failure → add to report.

### ❓ PDF download returns HTML or non-PDF

→ Treat as failed, log the URL in report.

------

# **7. Directory & File Structure**

```
project_root/
 ├── downloader.py
 ├── article_downloaded/
 │    └── (downloaded .pdf files)
 ├── download_failed_report.html
 ├── README.md
 └── requirements.txt
```

------

# **8. Future Enhancements (Not in v1.0)**

- Detect arXiv identifiers and auto-download arXiv PDFs
- Support Crossref DOI lookup for entries missing DOI
- Multithreaded downloading
- Conversion of HTML reports into searchable Markdown
- Exporting metadata into CSV
- Integration with local Zotero database (optional)
- GUI wrapper using PyQt or Tauri

------

# **9. Acceptance Criteria**

A build is considered complete when:

### ✔ All OA-available PDFs are downloaded successfully

### ✔ All unavailable PDFs appear in the HTML report

### ✔ CLI runs without errors across macOS & Linux

### ✔ Report file contains correct metadata + OA links

### ✔ The script handles 1,000+ references without crashing

### ✔ Only legally accessible URLs (Unpaywall OA PDFs) are used

------

