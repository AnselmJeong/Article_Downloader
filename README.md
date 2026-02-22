## Article Downloader (BibTeX + Unpaywall)

`PRL.md` 요구사항에 맞춘 **BibTeX 기반 Open Access PDF 다운로더**입니다.

### 요구사항
- Python **3.13+** (이 프로젝트 설정: `requires-python = ">=3.13"`)
- uv
- Chromium 브라우저 (Playwright)

### 설치 (uv)

```bash
uv sync
uv run playwright install chromium
```

### 사용법

```bash
uv run python downloader.py "My Library.bib"
```

### 주요 옵션
- `--output <dir>`: PDF 저장 폴더 (기본: `./article_downloaded/`)
- `--report <filename>`: 실패 HTML 리포트 파일명 (기본: `download_failed_report.html`)
- `--temp-report <filename>`: 브라우저 재시도 전 임시 실패 리포트 파일명  
  - 기본: `<report>.tmp_before_browser_retry.html`
- `--min-pubyear <int>`: 이 연도(포함) 이후 출판 논문만 다운로드 (기본: `2010`)  
  - year가 비어있거나 파싱 불가하면 필터 예외로 다운로드를 시도합니다.
- `--verbose`: 상세 로그 출력
- `--dry-run`: 다운로드 없이 OA 가능 여부만 확인하고 리포트 생성
- `--no-browser-retry`: 브라우저 기반 재시도 비활성화
- `--browser-headless`: 브라우저 재시도를 headless 모드로 실행
- `--browser-profile-dir <dir>`: 브라우저 세션/쿠키 저장 경로 (기본: `./.browser_profile`)
- `--browser-timeout <seconds>`: 브라우저 요청/페이지 타임아웃 (기본: `25.0`)
- `--browser-max-pdf-links <n>`: 페이지당 PDF 후보 링크 탐색 수 (기본: `12`)

예시:

```bash
uv run python downloader.py "My Library.bib" --verbose
uv run python downloader.py "My Library.bib" --dry-run
uv run python downloader.py "My Library.bib" --min-pubyear 2015
uv run python downloader.py "My Library.bib" --output pdfs --report failed.html
uv run python downloader.py "My Library.bib" --browser-profile-dir ./.browser_profile --verbose
```

### 동작 방식 (2단계)
1. Unpaywall + direct HTTP 다운로드를 먼저 수행  
2. 실패 항목으로 **임시 리포트**를 생성  
3. 실패 항목만 Playwright 브라우저 자동화로 재시도  
   - 쿠키 배너 자동 클릭 시도
   - `verify you are human`/captcha 감지 시 사용자 수동 해결 후 계속
   - 세션은 `--browser-profile-dir`에 저장되어 이후 재실행 시 재활용
4. 끝까지 실패한 항목만 **최종 실패 리포트**(`--report`)에 남김

### 출력물
- 다운로드된 PDF: `./article_downloaded/`
- 임시 실패 리포트: `<report>.tmp_before_browser_retry.html` (또는 `--temp-report`)
- 최종 실패 리포트: `download_failed_report.html`

### 주의
- Unpaywall API 요청에는 email이 필요하며, 현재 스크립트는 `anselmjeong@gmail.com`을 하드코딩하여 사용합니다.
- BibTeX에 DOI가 없는 경우, 제목 기반으로 Crossref를 조회해 DOI를 자동 탐색한 뒤 다운로드를 시도합니다(정확도는 제목 유사도에 의존).
- 일부 출판사 사이트는 캡차/인간 인증이 필요해 완전 무인 자동화가 어려울 수 있습니다.
