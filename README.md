## Article Downloader (BibTeX + Unpaywall)

`PRL.md` 요구사항에 맞춘 **BibTeX 기반 Open Access PDF 다운로더**입니다.

### 요구사항
- Python **3.13+** (이 프로젝트 설정: `requires-python = ">=3.13"`)
- uv

### 설치 (uv)

```bash
uv sync
```

### 사용법

```bash
uv run python downloader.py "My Library.bib"
```

### 주요 옵션
- `--output <dir>`: PDF 저장 폴더 (기본: `./article_downloaded/`)
- `--report <filename>`: 실패 HTML 리포트 파일명 (기본: `download_failed_report.html`)
- `--min-pubyear <int>`: 이 연도(포함) 이후 출판 논문만 다운로드 (기본: `2010`)  
  - year가 비어있거나 파싱 불가하면 필터 예외로 다운로드를 시도합니다.
- `--verbose`: 상세 로그 출력
- `--dry-run`: 다운로드 없이 OA 가능 여부만 확인하고 리포트 생성

예시:

```bash
uv run python downloader.py "My Library.bib" --verbose
uv run python downloader.py "My Library.bib" --dry-run
uv run python downloader.py "My Library.bib" --min-pubyear 2015
uv run python downloader.py "My Library.bib" --output pdfs --report failed.html
```

### 출력물
- 다운로드된 PDF: `./article_downloaded/`
- 실패 리포트: `download_failed_report.html`

### 주의
- Unpaywall API 요청에는 email이 필요하며, 현재 스크립트는 `anselmjeong@gmail.com`을 하드코딩하여 사용합니다.
- BibTeX에 DOI가 없는 경우, 제목 기반으로 Crossref를 조회해 DOI를 자동 탐색한 뒤 다운로드를 시도합니다(정확도는 제목 유사도에 의존).

