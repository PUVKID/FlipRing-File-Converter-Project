<!-- ky-reader:start -->
<a name="flipring-project"></a>
<p><a href="https://puvkid.github.io/PUVKID/?lang=ko#project=FlipRing-File-Converter-Project"><img alt="PUVKID" src="https://raw.githubusercontent.com/PUVKID/PUVKID/main/assets/pages-style/v1/logo.svg" width="38" /></a></p>
<h1 id="project-title">FlipRing</h1>

<!-- portfolio-doc-nav:start -->

[한국어](README.md) · [English](en/README.md) · [포트폴리오에서 보기 ↗](https://puvkid.github.io/PUVKID/?lang=ko#project=FlipRing-File-Converter-Project&view=doc)

**읽기 수준** · [1 입문](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md) · [2 초급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md) · [3 중급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md) · [4 고급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md) · [5 전문가](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)

<!-- portfolio-doc-nav:end -->
<p>로컬 파일 변환과 PDF 편집, 문자 인식을 한 작업 화면에 모았습니다.</p>
<p><a href="https://puvkid.github.io/PUVKID/?lang=ko#project=FlipRing-File-Converter-Project">포트폴리오에서 보기 ↗</a> &nbsp;·&nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=FlipRing-File-Converter-Project&amp;view=rounds">전체 차수</a> &nbsp;·&nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=FlipRing-File-Converter-Project&amp;view=docs">문서</a> &nbsp;·&nbsp; <a href="README.md">한국어</a> &nbsp;·&nbsp; <a href="en/README.md">English</a></p>
<p><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PUVKID/PUVKID/main/assets/pages-style/v1/FlipRing-File-Converter-Project-dark.svg" /><img alt="파일 드래그 → 원형 메뉴 호출 → 작업 형식 선택 → 변환·편집·OCR → 결과 파일 저장" src="https://raw.githubusercontent.com/PUVKID/PUVKID/main/assets/pages-style/v1/FlipRing-File-Converter-Project-light.svg" width="540" /></picture></p>
<p>파일 드래그 → 원형 메뉴 호출 → 작업 형식 선택 → 변환·편집·OCR → 결과 파일 저장</p>
<p><strong>읽기 수준</strong> &nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md">1 입문</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md">2 초급</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md">3 중급</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md">4 고급</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md">5 전문가</a></p>
<!-- ky-reader:end -->

<a name="-flipring-project"></a>

파일 변환과 PDF 편집·OCR을 한 화면에서 처리하는 Windows 앱입니다.

<!-- project-levels:start -->

## 1.15.0 · 간단한 화면과 실제 결과 미리보기

**자주 쓰는 네 메뉴와 파일 선택→형식→미리보기→실행 순서로 정리했습니다.**

[Windows 1.15.0 다운로드](https://github.com/PUVKID/FlipRing-File-Converter-Project/releases/tag/v1.15.0)에서 설치하려면 Setup.exe를, 압축을 풀어서 실행하려면 Windows ZIP을 선택하세요. ZIP 전체를 풀고 그 폴더에서 FlipRing을 실행합니다. Source ZIP은 빌드용입니다.

[버전별 다운로드](docs/DOWNLOADS.md)

미리보기는 128 MiB 이하의 입력 파일 한 개를 임시 복사해 변환합니다. 폴더는 입력으로 받지 않습니다. 표시되는 결과 크기는 실제 임시 변환 결과를 잰 값이며, 결과가 폴더이면 그 안의 파일 크기를 합산합니다. 60초가 지나면 취소를 요청하고, 작업이 끝난 뒤 임시 파일을 정리합니다. 손실 경고를 확인하고, 실패하면 원인에 맞는 해결 버튼을 사용합니다. 한국어·영어와 라이트·다크·시스템 테마, 기존 변환·PDF·OCR·빠른 작업은 유지합니다.

[차수 설명](docs/versions/1.15.0.md) · [소스](history/1.15.0/소스/) · [직전 전체 비교](docs/revision-audit/1.15.0.md) · [사용·제한](docs/1.15-사용안내.md) · [실제 배포 확인](docs/1.15.0_배포확인.md)

## 1.14.0 · 화면 간격과 Rust 테마 엔진

기존 작업 흐름을 유지하면서 내부 화면의 간격·글꼴·조작 상태를 통일합니다. 앱 기동과 테마 변경에서 Rust가 현재 팔레트의 Qt 스타일을 생성합니다. 두 테마의 Qt 소스 검사와 설정 저장을 확인했으며, 마우스 진입 강조를 낮추고 즉시 이탈 시 중지하도록 보완했습니다. Windows 재설치와 실제 이미지·문서 변환을 확인했습니다. [확인 범위와 남은 제한](docs/1.14.0_배포확인.md)을 함께 안내합니다.

[차수 설명](docs/versions/1.14.0.md) · [소스](history/1.14.0/소스/) · [1.13과 전체 비교](docs/revision-audit/1.14.0.md) · [현재 확인 범위](docs/1.14.0_배포확인.md)

## 1.13.0 · 작업 완성도 확장

전후 비교·호환 안내·선택 메타데이터 정리와 작업 복구를 확장했습니다. 실행 파일·설치 파일·전체 소스 ZIP을 빌드하고 구성 파일을 대조했습니다. Windows 설치와 설치 파일 전체 대조, 새 배포 실행본의 기동을 확인했습니다. 실제 탐색기의 Shift 드래그로 PNG·PDF 생성과 원본 보존·중앙 취소를 확인했습니다. 파일 선택창·PDF·OCR·검토 도구의 라이트·다크 화면과 모션도 사용자 직접 확인을 마쳤습니다. [배포 확인 범위](docs/1.13.0_배포확인.md)를 별도로 안내합니다.

[차수 설명](docs/versions/1.13.0.md) · [소스](history/1.13.0/소스/) · [직전 비교](docs/revision-audit/1.13.0-직전비교.md) · [최종 공개 소스 동기화 비교](docs/revision-audit/1.13.0-최종동기화.md)

## 1.12.1 · 문서 입력 보완

**ABW·DIF 입력, HWP·HWPX 그림 경계와 프리셋 간격을 보완했습니다.**

실행·설치 파일과 전체 소스를 빌드하고 Windows 설치·기동을 확인했습니다. 실제 탐색기 변환·취소와 생성 파일을 대조했으며 남은 확인 항목은 상세 문서에 기록했습니다.

[차수 설명](docs/versions/1.12.1.md) · [소스](history/1.12.1/소스/) · [직전 비교](docs/revision-audit/1.12.1.md)

Pandoc 3.13에서 3.14로의 설치·재탐지는 실제 설치 백엔드에서 종료 코드 0으로 확인했습니다. 앱 설치 버튼 클릭 시험과는 구분합니다.

## 1.12.0 · 빠른 작업과 라이트·다크 테마

**저장한 변환 설정을 Shift 드래그로 바로 실행합니다.**

폴더 구조를 유지한 일괄 변환, 목표 용량과 전후 비교, 대기열·결과 정리·되돌리기를 추가했습니다. 화면 테마는 라이트·다크·시스템을 저장하며 외부 도구는 앱의 설치 버튼으로 설치합니다.

[1.12 사용법과 50가지 개선](docs/versions/1.12.0.md) · [설치 파일과 전체 소스](https://github.com/PUVKID/FlipRing-File-Converter-Project/releases/tag/v1.12.0)

## 읽는 수준 선택

| 수준 | 이 안내에서 읽을 내용 |
| :--- | :--- |
| **[레벨 1 · 입문](docs/읽기안내/레벨1.md)** | 낯선 용어를 풀어 쓰며 실제 동작·예시·오해하기 쉬운 범위를 읽습니다. |
| **[레벨 2 · 초급](docs/읽기안내/레벨2.md)** | 입력·처리·출력과 기능 사이의 연결, 차수 변화를 따라갑니다. |
| **[레벨 3 · 중급](docs/읽기안내/레벨3.md)** | 준비 조건·사용 순서·설정·결과 및 실패 확인 방법을 읽습니다. |
| **[레벨 4 · 고급](docs/읽기안내/레벨4.md)** | 모듈 설계·상태 전이·검증 경계와 구현 선택을 검토합니다. |
| **[레벨 5 · 전문가](docs/읽기안내/레벨5.md)** | 실제 코드·프로토콜·설정값·전체 비교와 측정 근거를 대조합니다. |
<!-- project-levels:end -->

## 1.11.0 · 간단한 기본 화면과 문서 변환

파일 선택 → 형식 선택 → 변환으로 시작하고, PDF·OCR의 세부 설정은 고급 옵션에서 펼칩니다.

HWP·HWPX 읽기·다른 형식 변환을 유지하며 DOCX·TXT·HWP5·HWPX에서 HWP·HWPX로 저장하는 제한된 로컬 변환을 제공합니다.

단순 문단·굵게/기울임·직사각형 표·PNG/JPEG 그림을 다루고 지원하지 않는 구조는 거부합니다.

HWP5 저장은 실험적이며 HWP3 출력은 제공하지 않습니다.

병합·중첩 표, 수식·주석·필드와 떠 있거나 회전한 그림 등 지원하지 않는 복잡한 구조는 거부합니다.

모든 HWPX 사용자 부품·글꼴·쪽 배치의 완전 보존이나 외부 뷰어 시 각 일치를 보장하지 않습니다.

HWP·HWPX의 PDF·Word 등 기존 읽기 변환과 Office 문서 변환에는 LibreOffice가 필요하며 HWP 읽기에는 H2Orestart·Java를 사용합니다.

초기 Excel 2007 Beta2 XLSB는 지원하지 않습니다.

일부 영상·오디오·문서 기능은 FFmpeg·Pandoc 등 별도 도우미가 필요합니다.

실행 파일과 설치 파일에는 코드 서명 인증서가 적용되지 않았습니다.

[1.10 개발 이력](docs/versions/1.10.0.md) · [1.11 실제 검사](docs/versions/1.11.0.md) · [전체 소스](https://github.com/PUVKID/FlipRing-File-Converter-Project/releases/download/v1.11.0/FlipRing-1.11.0-Source.zip)

**기술 분류:** 데스크톱 소프트웨어 › Qt·문서 처리 › 파일 변환·PDF·OCR

`Python`
`PySide6`
`Rust`
`Windows`

[빠른 시작](#quick-start) · [저장소 구성](#repository-structure) · [입출력 구성](#data-settings)

[핵심 구성](#input-processing-output)

[전체 차수·원본 비교](docs/REVISION_INDEX.md) · [English revision index](en/docs/REVISION_INDEX.md) · [공개 상태 재확인](docs/2026-11-02_공개반영재개검증.md) · [검사 실행 구성 보완](docs/2026-11-02_검사실행구성보완.md)

<a name="implementation-details"></a>

<a name="-파일-선택부터-결과-보존까지"></a>

## 파일 선택부터 결과 보존까지

- **앱과 변환**: `app.py`가 창·트레이·파일 선택을 연결하고 `engine.py`는 입력 종류와 가능한 목표 형식·외부 변환 도구를 판별합니다.
- **PDF와 사전 점검**: `pdf_panel.py`와 `pdf_tools.py`는 PDF 요청을 구성·실행하며, `flipring_workflow.py`는 이름별 프리셋과 파일별 사전 점검을 맡습니다.
- **미리보기와 작업 공간**: `preview_panel.py`·`pdf_pages.py`는 미리보기와 페이지 작업을, 후속 `workspace_core.py`·`workspace_ui.py`는 레시피·감시 폴더·검색 중심의 작업 공간을 구성합니다.

**파일을 선택하고 목표 형식이나 작업, 페이지와 품질을 지정합니다.**

필요한 도구와 입력·출력 공간을 확인한 뒤 작업 큐에서 처리하고 결과 파일을 엽니다. 변환 성공 표시가 OCR 문맥이나 행·열 복원 품질까지 보증하지는 않으므로 결과를 직접 확인합니다.

입력·출력 경로가 작업 기록에 남을 수 있습니다.

1.7.0부터 보존된 프리셋 검증 조건은 다음과 같습니다.

- 이름은 1~80 자이며 대소문자를 무시한 중복 이름을 거부합니다. convert/pdf 종류와 허용 옵션만 저장합니다.
- PDF 회전 90/180/270·품질 20\~95·DPI 60\~600·PSM 3/6/11·OCR 언어 kor+eng/kor/eng를 검사합니다.
- 손상된 프리셋은 오류를 보존하고 덮어 쓰지 않습니다. 정상 저장만 임시 JSON의 flush/fsync·교체를 사용합니다.

사전 점검의 공간 값은 입력 4 배 +64MiB라는 보수적 추정입니다.

입력 부재·미지원 형식·외부 도우미 부재·공간 부족·쓰기 실패를 서로 다른 코드로 돌려 주므로 같은 오류로 뭉뚱그려 재시도하지 않습니다.

FFmpeg·LibreOffice·Tesseract 등은 선택한 기능에 필요한 경우 준비하고 원본은 별도 보존합니다.

1.9.0은 레시피·Ctrl +K 검색·사용자가 켜는 감시 폴더·OCR 교정·개인 정보 후보 검토를 확장합니다.

검증 기록의 249개 회귀와 설치 제품 626 파일 대조는 당시 범위의 검사이며 모든 문서의 변환 품질 측정은 아닙니다.

화면 수정 전 부분 보관본은 독립 설치 패키지가 아니므로 차수 표의 자료 성격을 먼저 확인합니다.

[각 차수의 코드·조건·관측·전체 비교](docs/REVISION_INDEX.md)

<a name="overview"></a>

<a name="latest-changes"></a>
<a name="-최신차수에서-달라진-점"></a>

<a id="최신차수에서-달라진-점"></a>

## 이전 1.9.0 작업 공간과 1.11.0 검증 기록

[1.11.0 당시 검사와 배포 구성](docs/versions/1.11.0.md)과 [1.15.0 공개 배포](https://github.com/PUVKID/FlipRing-File-Converter-Project/releases/tag/v1.15.0)를 각각 확인할 수 있습니다.

아래는 앞선 1.9.0 공개 기준의 화면·사용 예입니다.

**1.9.0 · 파일 작업 공간과 검토 도구**

파일을 모은 뒤 목표 형식·용량·페이지 규격과 처리 순서를 한 작업 공간에서 지정하도록 확장합니다. 원본을 보존한 새 결과 저장과 로컬 처리를 기본으로 합니다.

- Ctrl+K 빠른 명령창, 이름 규칙 복사, 기록 검색·필터·복사와 휠 개인화를 연결합니다.
- 파일 카드에서 PDF·이미지 조합과 레시피를 구성하고, 사용자가 켠 감시 폴더에서 안정된 입력에 같은 처리 순서를 적용합니다.
- OCR 교정·전후 비교·흐림/중복/개인 정보 후보 검토와 사용자가 확인한 영역 가림을 제공합니다. 후보 탐지가 모든 문제를 찾아내거나 OCR이 원래 문서 배치를 완전히 복원한다고 보장하지 않습니다.
- 클립보드와 사용자가 직접 시작한 화면 영역 캡처를 입력으로 받습니다. 실제 작업의 대기·실행·결과를 표시하고 모션 감소 설정을 유지합니다.
- [1.9 구현·실제 검사·제한](docs/versions/1.9.0.md) · [사용 안내](소스/1.9-확장안내.md) · [직전 1.8과 전체 비교](docs/revision-audit/1.9.0.md)

<a name="️-작업-공간과-실제-작업-모션"></a>

### 작업 공간과 실제 작업 모션

<div align="center">

![플립링 1.9 한국어 작업 공간의 실제 Qt 렌더](assets/screenshots/1.9.0/workspace-ko.png)

</div>

[영어 작업 공간](assets/screenshots/1.9.0/workspace-en.png)도 같은 파일 선택·작업 단계·주요 옵션을 제공합니다. 아래 움직임은 실제 작업 상태를 따라 파일 카드와 완료 표시가 변하는 Qt 영역을 기록한 것입니다. 정지 이미지를 기능 화면으로 붙인 구성이 아닙니다.

<div align="center">

![실제 작업 신호에 연결된 파일 카드와 완료 모션](assets/screenshots/1.9.0/actual-workflow.gif)

</div>

**화면 자료는 Qt 가상 화면에서 만든 앱 렌더입니다.**

실제 모니터 배율 변경·물리 Shift 드래그·프레임 속도 검증과 구분합니다. 전체 렌더 범위는 5 조건 160장, 대표 시각 검토는 9장으로 구분하며 이 첫 화면에는 개인 사용자 경로가 없는 한국어·영어 화면과 실제 작업 모션만 사용합니다.

<a name="-설치본과-공개-소스"></a>

### 설치본과 공개 소스

새 실행 프로그램·설치 파일·전체 실행 자산과 법적 자료는 로컬 1.9 납품 폴더에서 제공합니다.

이 저장소는 제품 소스·검사 도구·안내와 기존 공개 자산·라이선스를 보관하며 대용량 실행·설치 바이너리를 새로 업로드하지 않습니다.

새 설치본의 실제 확인 결과와 파일 크기·해시는 [1.9 상세 기록](docs/versions/1.9.0.md)에 연결합니다. [기존 회귀 도구](tools19/regression19.py) · [신규 검사 도구](tools19/new_suites19.py)는 실행 환경이 준비된 저장소의 `소스/`를 기준으로 동작합니다.

현행 공개 소스에 남아 있던 이전 버전의 자동 생성 `FlipRing.spec`·`installer.iss`는 기준 원문과 대조한 뒤 제거합니다.

새 `build.py`가 실제 빌드 경로에 맞춰 다시 생성하므로 별도로 보관된 이전 버전 설정을 새 버전에 사용하지 않습니다.

로컬 전체 소스의 새 생성 파일과 기존 역사 원문은 보존합니다.

두 공개 파일의 삭제도 전체 변경 비교에 포함합니다.

**1.8.0 · 고정 창과 세부 디자인**

- 기본 창을 1160×820 논리 픽셀로 고정하고 메뉴·작업·원본/결과의 구분을 보강했습니다.
- 파일·폴더 선택창, PDF 페이지 번호, 고배율 아이콘·미리보기와 작은 화면의 스크롤 접근을 보완했습니다.
- [1.8.0 읽기 안내](docs/versions/1.8.0-reading.md) · [화면 안내](소스/1.8-화면안내.md)
- [163개 기능 검사와 모션 동기화 검증](docs/2026-11-02_검사실행구성보완.md)을 별도로 기록했습니다. 이 후속 기록은 보존된 1.8.0 제품과 검사 실행에 관한 자료입니다.
- 개발 검증에 사용하는 [출력 수집기](tools/release_capture.py)와 [회귀 검사 전체 소스](tools/test_release_capture.py)도 함께 보관합니다.

1.7.0 · 파일별 작업 흐름과 PDF 페이지 편집

- 원본·결과 이미지 미리보기, 파일별 대기·완료·실패·취소와 실패만 재시도, 기본·사용자 프리셋을 연결했습니다.
- PDF 실제 썸네일의 드래그 순서 변경·다중 선택·회전·삭제·추출·확대와 새 파일 저장을 추가했습니다.
- 입력·도우미·쓰기·공간 점검, 별도 설정 화면과 저장되는 모션 줄이기를 제공합니다.
- 기존 Shift 원형 메뉴, 원본 보존, PDF·한영 OCR, 언어 설정과 기록의 탐색기 선택을 유지합니다.
- [1.7 변경과 검증 범위](docs/versions/1.7.0.md) · [사용 방법과 검사 재현](소스/1.7-새기능안내.md)

**기본 구조** — 원형 메뉴·트레이와 변환·PDF 처리

원형 메뉴와 작업 큐를 중심으로 파일 변환과 PDF 처리를 연결했습니다.

- app.py는 Shift를 누른 채 파일을 끄는 입력을 감시하고 원형 메뉴·트레이·작업 큐를 연결합니다. 일반 변환과 PDF 작업은 각각 단일 작업 스레드이며 두 큐를 동시에 실행하지 않습니다.
- engine.convert는 파일 종류별 도구를 선택하고 같은 드라이브 임시 폴더에서 처리한 뒤 새 이름으로 이동합니다. 압축의 상위·절대 경로와 링크를 검사합니다.
- pdf_tools와 pdf_panel은 페이지 추출·삭제·회전·압축·OCR 출력 옵션을 처리합니다. PDF 결과는 배타적 생성으로 덮어 쓰기를 피하며 OCR의 행·열은 글자 위치에서 추정합니다.
- studio_ui·ui_motion은 화면과 유한 애니메이션을 구성합니다. 최근 기록은 입력·출력·오류를 최대 200개 보관하므로 운영 파일 경로를 포함할 수 있습니다.

[기본 구조 안내](docs/versions/%EA%B8%B0%EB%B3%B8.md) · [전체 차수 의미 비교](docs/VERSIONS.md)

### 확인된 전체 버전과 보존 기준본

| 확인된 버전·기준본 | 보존 범위 | 소스·설명 | 비교 |
| :---: | :--- | :---: | :--- |
| **1.2.0** | 설치 구성의 AppVersion =1.2.0으로 확인한 이전 Mono 소스 | [폴더](history/1.2.0/) · [설명](docs/versions/1.2.0.md) | 직전 비교 대상·순서 근거 없음 |
| **부드러운디자인-작업전** | app·PDF 화면·GUI 검사만 남은 부분 기준본 | [폴더](history/부드러운디자인-작업전/) · [설명](docs/versions/부드러운디자인-작업전.md) | 직전 비교 대상·순서 근거 없음 |
| **버튼모션-작업전** | app·GUI 검사만 남은 부분 기준본 | [폴더](history/버튼모션-작업전/) · [설명](docs/versions/버튼모션-작업전.md) | 직전 비교 대상·순서 근거 없음 |
| **콤보-작업전** | app·GUI 검사만 남은 부분 기준본 | [폴더](history/콤보-작업전/) · [설명](docs/versions/콤보-작업전.md) | 직전 비교 대상·순서 근거 없음 |
| **탭잔상-작업전** | app·GUI 검사만 남은 부분 기준본 | [폴더](history/탭잔상-작업전/) · [설명](docs/versions/탭잔상-작업전.md) | 직전 비교 대상·순서 근거 없음 |
| **호버대비-작업전** | app·GUI 검사만 남은 부분 기준본 | [폴더](history/호버대비-작업전/) · [설명](docs/versions/호버대비-작업전.md) | 직전 비교 대상·순서 근거 없음 |
| **1.4.0** | 설치 구성의 AppVersion =1.4.0으로 확인한 스튜디오 재설계 전 소스 | [폴더](history/1.4.0/) · [설명](docs/versions/1.4.0.md) | [1.2.0 대비 전체 차이](docs/diffs/1.4.0.patch) |
| **내부 모션-작업 전** | 내부 모션 확장 전 보존된 11개 Python 파일 | [폴더](history/내부모션-작업전/) · [설명](docs/versions/내부모션-작업전.md) | [1.4.0 대비 전체 차이](docs/diffs/내부모션-작업전.patch) |
| **1.6.0** | 설치 구성의 AppVersion =1.6.0으로 확인한 이번 작업 전 소스 | [폴더](history/1.6.0/) · [한국어 요약](docs/versions/1.6.0-reading.md) · [한국어 Markdown 원문](docs/versions/1.6.0.md) | [1.4.0 대비 전체 차이](docs/diffs/1.6.0.patch) |
| **1.7.0** | 이번 작업 흐름 확장 소스.<br>설치·실제 조작 결과는 별도 검증 기록으로 구분 | [폴더](history/1.7.0/) · [설명](docs/versions/1.7.0.md) | [1.6.0 대비 전체 차이](docs/diffs/1.7.0.patch) |
| **1.8.0** | 고정 창·영역 구분·배율 렌더 개선 | [폴더](history/1.8.0/) · [1.8.0 읽기 안내](docs/versions/1.8.0-reading.md) | [1.7.0 대비 전체 차이](docs/diffs/1.8.0.patch) |
| **1.9.0** | 작업 공간·레시피·OCR 검토와 실제 상태 모션 확장 | [폴더](history/1.9.0/) · [설명](docs/versions/1.9.0.md) | [1.8.0 대비 전체 차이](docs/revision-audit/1.9.0.md) |

원래 1차·2차와 보존 파일의 대응은 확인되지 않았습니다. 1.3·1.5의 완전한 최종 소스도 확인되지 않아 번호를 만들어 채우지 않습니다. [보존 범위와 비교 한계](docs/VERSIONS.md)를 함께 확인해 주세요.

<a name="preview"></a>

### 이전 1.8 고정 창 설정 화면

<div align="center">

![플립링 1.8 설정 화면의 Qt 렌더링](assets/screenshot-1.8-settings.png)

</div>

**1160×820 논리 픽셀에서 생성한 Qt 자체 정지 렌더입니다.**

실제 Windows 화면 캡처·모니터 배율 변경이나 프레임 속도 증거와 구분합니다. 아래 기존 구성 자료는 이전 보존 버전의 설명도 포함합니다.

<div id="input-processing-output"></div>

<a name="-입력처리출력"></a>

## 입력·처리·출력

| 단계 | 이 프로젝트에서 다루는 내용 |
| :---: | :--- |
| **입력** | 로컬 이미지·문서·미디어·PDF |
| **처리** | PySide6 UI, 변환 엔진·외부 도구, 페이지 편집·Tesseract OCR |
| **출력** | 새 형식 파일·편집 PDF·인식 문서 |

---

<a name="introduction"></a>

<a name="-프로젝트-소개"></a>

## 프로젝트 소개

파일 변환부터 PDF 정리까지 한 화면에서 이어서 할 수 있도록 만든 도구입니다.

플립링은 파일 형식을 분류해 가능한 출력 형식을 보여주고, Python 라이브러리 또는 외부 변환 도구로 작업을 수행합니다. PDF 화면에서는 페이지 편집과 OCR 작업을 별도로 제공합니다.

| 기능 | 구현 내용 |
| :---: | :--- |
| **파일 변환** | 이미지·문서·오디오·비디오·표·자막·압축 형식 처리 |
| **원형 메뉴** | 지원 형식 선택과 트레이 중심의 Windows 인터페이스 |
| **PDF 편집** | 병합·분할·추출·삭제·회전·압축 |
| **PDF·이미지 변환** | 이미지를 PDF로 묶거나 PDF 페이지를 이미지로 저장 |
| **OCR** | Tesseract를 이용한 한국어·영어 인식과 문서 출력 |
| **결과 보존** | 기존 이름과 충돌하면 새 이름으로 출력 |

![흐름도 · 선택한 파일 → 형식 분류와 출력 선택 → Python 변환 → FFmpeg / Pandoc / LibreOffice → PDF 작업과 OCR → 새 결과 파일](docs/images/portfolio-flow/c0f5deb6ffe6814f.png)

<details>
<summary>Mermaid 원문</summary>

```mermaid
flowchart LR
    A[선택한 파일] --> B[형식 분류와 출력 선택]
    B --> C[Python 변환]
    B --> D[FFmpeg / Pandoc / LibreOffice]
    A --> E[PDF 작업과 OCR]
    C --> F[새 결과 파일]
    D --> F
    E --> F
```

</details>

<div id="repository-structure"></div>

<a name="-저장소-구성"></a>

## 저장소 구성

```text
.
├── 소스/
│   ├── app.py
│   ├── engine.py
│   ├── pdf_tools.py
│   ├── pdf_panel.py
│   ├── studio_ui.py
│   ├── ui_motion.py
│   ├── i18n.py
│   ├── requirements-lock.txt
│   ├── build.py
│   ├── package.py
│   ├── test_engine.py
│   ├── test_gui.py
│   ├── test_pdf_tools.py
│   └── licenses/
└── docs/VERSIONS.md
```

- [앱 진입점](소스/app.py)과 [변환 엔진](소스/engine.py).
- [PDF 처리](소스/pdf_tools.py)와 [PDF 화면](소스/pdf_panel.py).
- [고정 의존성](소스/requirements-lock.txt), [기존 라이선스](소스/LICENSE.txt), [버전 기록](docs/VERSIONS.md).

<a name="implementation"></a>

<a name="-주요-기술과-처리-방식"></a>

## 주요 기술과 처리 방식

**파일 종류에 따라 처리 도구가 달라집니다.**

Pillow·pi-heif는 이미지, pypdfium2·pypdf는 PDF 읽기와 편집, python-docx·ReportLab은 문서 생성을 맡습니다. 표 형태의 OCR 출력은 글자의 위치에서 행·열을 추정하므로 복잡한 표를 완전히 복원한다고 보장하지 않습니다.

`engine.convert()`는 원본과 같은 드라이브의 임시 폴더에서 변환한 뒤 새 이름으로 이동합니다. 압축 내부의 상위 경로·절대 경로와 링크를 검사합니다. PDF 출력은 배타적 파일 생성으로 기존 결과 덮어쓰기를 피하도록 구성합니다.

<a name="️-트레이와-원형-메뉴"></a>

### 트레이와 원형 메뉴

**기본 조합은 Shift를 누른 채 탐색기·바탕 화면에서 파일을 끌기입니다.**

앱은 30ms 간격으로 입력 상태를 확인하고 10px보다 큰 이동에서 원형 메뉴를 띄웁니다. 메뉴에 실제로 전달된 로컬 파일을 확인하고 복사 동작으로 드롭을 받아 변환합니다.

중앙·지원하지 않는 영역에서는 변환하지 않습니다.

창의 닫기 버튼은 앱을 트레이로 숨깁니다. 종료는 트레이 메뉴에서 선택하며, 변환 작업이 남아 있으면 완료를 기다리도록 안내합니다. 일반 변환과 PDF 작업은 각각 단일 작업 스레드를 사용하고 두 큐를 동시에 실행하지 않습니다.

도움 도구 화면은 설치 명령을 클립보드에 복사하며 자동 설치하지 않습니다.

<a name="-화면과-기록"></a>

### 화면과 기록

화면은 PySide6와 QPainter로 그리며 앱 전용 SUIT Regular·Medium·SemiBold 글꼴을 읽습니다.

버튼·선택·상태 피드백은 유한 애니메이션이며 숨긴 화면에서는 멈춥니다. 도구팁은 파일명과 오류를 일반 텍스트로 표시합니다.

최근 변환 기록은 최대 200개이며 입력·출력 경로와 오류를 포함합니다. 기록 파일이 손상되면 오류 표시와 함께 기존 파일을 덮어쓰지 않도록 처리합니다. 기록의 결과를 더블 클릭하면 해당 파일을 실행하지 않고 탐색기에서 선택합니다.

<a name="-pdf-작업과-인식-옵션"></a>

### PDF 작업과 인식 옵션

| 옵션 | 화면의 실제 값 |
| :---: | :--- |
| **페이지 선택** | 전체 또는 `1,3-5`; 삭제에는 명시 범위 필요 |
| **회전** | 90°·180°·270° |
| **이미지 품질** | 20~95, 기본 80 |
| **해상도** | 60~600 DPI, 기본 200 |
| **OCR 언어** | 한국어+영어, 한국어, 영어 |
| **OCR 배치** | 자동 PSM 3, 단일 블록 6, 흩어진 글자 11 |
| **인식 결과** | 검색 PDF·TXT·DOCX·XLSX |

검색 PDF는 페이지를 이미지로 재구성하고 인식 텍스트 층을 추가합니다. Word·Excel은 글자 좌표로 행과 열을 추정하므로 원래 배치나 병합 셀을 완전히 복원하지 않습니다.

이미지 재압축은 손실 방식이며 무손실 정리도 파일 크기 감소를 보장하지 않습니다. 취소 요청은 작업에 전달하고 이미 완성한 결과를 유지합니다.

<div id="quick-start"></div>

<a name="-빠른-시작"></a>

## 빠른 시작

Windows Python 환경에서 의존성을 준비합니다. 1.14.0의 실제 테마 생성에는 Rust 엔진도 필요합니다. 실행용 도우미를 포함한 전체 소스 ZIP과 공개 Git 코드의 범위는 다르며, 전체 재빌드에는 [이번 차수 빌드 방법](history/1.14.0/소스/빌드방법.md)을 따릅니다.

```powershell
cd "소스"
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements-lock.txt
```

이 공개 사본에는 기존 SUIT 자산과 `소스/assets/NanumGothicBold.ttf`, 화면 자산·법적 고지와 처리 코드가 있습니다. 1.14.0의 앱 글꼴은 나눔고딕 Bold 700입니다. 도우미의 전체 실행 구성과 OCR 언어 자료는 고객용 전체 소스 ZIP과 Windows 배포 구성에서 확인합니다.

OCR·압축 기능에 필요한 `tesseract.exe`와 7-Zip 실행 바이너리는 포함되어 있지 않습니다.

필요한 실행 환경과 기능별 도구를 따로 준비해야 하며, 소스만으로 배포 앱과 동일한 실행이나 재빌드를 보장하지 않습니다.

필요한 자산을 정당한 배포 원본에서 준비한 개발 환경의 진입점은 다음과 같습니다.

`--settings`는 작업 창을 표시합니다. 인자 없는 일반 실행은 트레이에 상주합니다. 1.14.0은 `assets/NanumGothicBold.ttf`를 앱에 등록하며, 글꼴이나 동봉 Rust 엔진을 읽지 못하면 시작 오류를 표시합니다. Git 사본에서 직접 실행할 때는 먼저 Rust 2024 edition을 지원하는 도구체인과 MSVC·Windows SDK를 준비해 다음과 같이 엔진을 빌드합니다. 설치본 고객에게 Python·Rust 개발 환경을 요구하는 절차는 아닙니다.

```powershell
Push-Location ".\rust\astryx-theme"
$env:RUSTFLAGS = "-C target-feature=+crt-static"
cargo build --release --locked
Pop-Location
New-Item -ItemType Directory -Path ".\vendor\astryx" -Force
Copy-Item -LiteralPath ".\rust\astryx-theme\target\release\astryx-theme.exe" -Destination ".\vendor\astryx\astryx-theme.exe"
.\.venv\Scripts\python app.py --settings
```

빌드 스크립트는 PyInstaller와 Inno Setup을 사용하며 기존 출력 폴더가 있으면 중단합니다. `build.py`는 추가 배포 자산·고지 파일도 참조하므로 빌드 전에 해당 입력을 함께 준비해야 합니다.

<div id="data-settings"></div>

<a name="-입출력과-도구-구성"></a>

## 입출력과 도구 구성

| 작업 | 사용 도구·입력 |
| :--- | :--- |
| **오디오·비디오** | FFmpeg |
| **전자책·일부 문서** | Pandoc |
| **Office 문서·발표·표** | LibreOffice |
| **RAR 처리** | 로컬 배포물에 동봉한 7-Zip 26.05 해제 도구 |
| **OCR** | Tesseract와 `kor`, `eng` 언어 자료 |
| **PDF 페이지 선택** | `1,3-5` 형태의 1부터 시작하는 범위 |

PDF 작업은 암호화된 PDF를 거부합니다. 이미지 PDF에서 텍스트를 얻으려면 OCR이 필요하며, 일반 텍스트 추출과 OCR은 별도 경로입니다. 변환 결과의 레이아웃·수식·매크로 등 원본 특성은 형식과 도구에 따라 달라질 수 있습니다.

<a name="️-로컬-설정과-검사-코드"></a>

### 로컬 설정과 검사 코드

이전 1.8 설정과 기록은 `%LOCALAPPDATA%/PUVKID/DragWheel/`에 보존합니다.

새 1.9는 별도 사용자 데이터 경계를 사용하며 [차수 안내](docs/versions/1.9.0.md)에 실제 확인 범위를 기록합니다. `running.lock`으로 중복 실행을 막습니다.

Windows 자동 시작을 사용자가 켜면 현재 사용자의 Run 레지스트리에 등록합니다.

이 설정·기록은 개인 운영 자료이므로 공개 코드와 분리해 보관합니다.

[변환 검사](소스/test_engine.py)는 생성한 파일과 사용 가능한 변환 도구를 다룹니다. [PDF·OCR 검사](소스/test_pdf_tools.py)는 페이지 편집·원본 해시·좌표 표·프로세스 시간 제한 및 취소를 검사하며, `--ocr`는 실제 Tesseract 검사, `--gui`는 Qt 화면·스레드·상태 복구 검사를 추가합니다.

Windows 글꼴·운영 체제 API와 선택한 기능의 실행 파일이 필요합니다.

<a name="troubleshooting"></a>

<a name="️-문제-해결"></a>

## 문제 해결

| 증상 | 확인할 내용 |
| :--- | :--- |
| **변환 도구를 찾지 못함** | FFmpeg·Pandoc·LibreOffice 설치와 검색 경로 |
| **실행했지만 창이 보이지 않음** | 트레이 메뉴 또는 `app.py --settings` |
| **종료가 거부됨** | 일반 변환·PDF 작업 완료 여부 |
| **OCR 구성 누락** | Tesseract 실행 파일과 언어 자료 |
| **글꼴·화면 자산 오류** | 동봉된 `assets/` 글꼴·자산의 실제 경로와 필수 파일 누락 여부 |
| **PDF 페이지 범위 오류** | 1부터 시작하는 범위와 실제 페이지 수 |
| **PDF가 거부됨** | 암호화·빈 문서·손상 여부 |
| **압축 변환이 거부됨** | 절대 경로·상위 경로·심볼릭 링크 포함 여부 |

기존 MIT 라이선스는 [적용 범위 문서](소스/LICENSE.txt)를 따릅니다. 외부 구성요소와 글꼴의 별도 라이선스도 함께 확인하세요.

보관된 [외부 구성요소 라이선스 파일](소스/licenses/)과 함께 [Mesa 공식 라이선스 문서](https://docs.mesa3d.org/license.html), [FreeType 공식 라이선스 문서](https://freetype.org/license.html)를 참고하세요. 보관된 Mesa HTML은 라이선스 페이지 사본입니다. 사이트 메뉴와 다른 페이지는 Mesa 공식 문서에서 열 수 있습니다.

---

<div align="center">

선택하고, 변환하고, 새 결과로 보관합니다.

</div>

<!-- apps-revision-audit -->
<a name="-모든-차수보관본과-전체-차이"></a>

## 모든 차수·보관본과 전체 차이

**각 차수의 소스·설정·리소스·사용법·설계를 함께 보관합니다.**

부분 자료와 실제 제품 버전을 각 설명에서 구분합니다.

| 차수·자료 | 자료 폴더·원본 | 상세 설명 · 직전 비교·범위 |
| :---: | :--- | :--- |
| **1.2.0** | [자료 폴더](history/1.2.0) | [상세 설명](docs/versions/1.2.0.md)<br>[전체 비교·범위](docs/revision-audit/1.2.0.md) · [English](en/docs/versions/1.2.0.md) |
| **1.4.0** | [자료 폴더](history/1.4.0) | [상세 설명](docs/versions/1.4.0.md)<br>[전체 비교·범위](docs/revision-audit/1.4.0.md) · [English](en/docs/versions/1.4.0.md) |
| **1.6.0** | [자료 폴더](history/1.6.0) | [한국어 Markdown 원문](docs/versions/1.6.0.md)<br>[전체 비교·범위](docs/revision-audit/1.6.0.md) · [한국어 읽기 안내](docs/versions/1.6.0-reading.md) · [English](en/docs/versions/1.6.0.md) |
| **1.7.0** | [자료 폴더](history/1.7.0) | [상세 설명](docs/versions/1.7.0.md)<br>[전체 비교·범위](docs/revision-audit/1.7.0.md) · [English](en/docs/versions/1.7.0.md) |
| **1.8.0** | [자료 폴더](history/1.8.0) | [1.8.0 읽기 안내](docs/versions/1.8.0-reading.md)<br>[전체 비교·범위](docs/revision-audit/1.8.0.md) · [English](en/docs/versions/1.8.0.md) |
| **1.9.0** | [자료 폴더](history/1.9.0) | [상세 설명](docs/versions/1.9.0.md)<br>[전체 비교·범위](docs/revision-audit/1.9.0.md) · [English](en/docs/versions/1.9.0.md) |
| **1.10.0** | [폴더](history/1.10.0/) | [설명](docs/versions/1.10.0.md)<br>[전체 비교](docs/revision-audit/1.10.0.md) · [English](en/docs/versions/1.10.0.md) |
| **1.11.0** | [폴더](history/1.11.0/) | [설명](docs/versions/1.11.0.md)<br>[전체 비교](docs/revision-audit/1.11.0.md) · [English](en/docs/versions/1.11.0.md) |
| **1.12.0** | [폴더](history/1.12.0/) | [설명](docs/versions/1.12.0.md)<br>[전체 비교](docs/revision-audit/1.12.0.md) · [English](en/docs/versions/1.12.0.md) |
| **1.12.1** | [폴더](history/1.12.1/) | [설명](docs/versions/1.12.1.md)<br>[전체 비교](docs/revision-audit/1.12.1.md) · [English](en/docs/versions/1.12.1.md) |
| **1.13.0** | [폴더](history/1.13.0/) | [설명](docs/versions/1.13.0.md)<br>[전체 비교](docs/revision-audit/1.13.0-직전비교.md) · [English](en/docs/versions/1.13.0.md) |
| **1.14.0** | [폴더](history/1.14.0/) | [설명](docs/versions/1.14.0.md)<br>[전체 비교](docs/revision-audit/1.14.0.md) · [English](en/docs/versions/1.14.0.md) |
| **1.15.0** | [폴더](history/1.15.0/) | [설명](docs/versions/1.15.0.md) · [전체 비교](docs/revision-audit/1.15.0.md) · [English](en/docs/versions/1.15.0.md) |

### 이름이 붙은 보관 자료와 소스

| 차수·자료 | 자료 폴더·원본 | 상세 설명 · 직전 비교·범위 |
| :---: | :--- | :--- |
| **부드러운디자인-작업전** | [자료 폴더](history/%EB%B6%80%EB%93%9C%EB%9F%AC%EC%9A%B4%EB%94%94%EC%9E%90%EC%9D%B8-%EC%9E%91%EC%97%85%EC%A0%84) | [상세 설명](docs/versions/%EB%B6%80%EB%93%9C%EB%9F%AC%EC%9A%B4%EB%94%94%EC%9E%90%EC%9D%B8-%EC%9E%91%EC%97%85%EC%A0%84.md)<br>[전체 비교·범위](docs/revision-audit/%EB%B6%80%EB%93%9C%EB%9F%AC%EC%9A%B4%EB%94%94%EC%9E%90%EC%9D%B8-%EC%9E%91%EC%97%85%EC%A0%84.md) |
| **버튼모션-작업전** | [자료 폴더](history/%EB%B2%84%ED%8A%BC%EB%AA%A8%EC%85%98-%EC%9E%91%EC%97%85%EC%A0%84) | [상세 설명](docs/versions/%EB%B2%84%ED%8A%BC%EB%AA%A8%EC%85%98-%EC%9E%91%EC%97%85%EC%A0%84.md)<br>[전체 비교·범위](docs/revision-audit/%EB%B2%84%ED%8A%BC%EB%AA%A8%EC%85%98-%EC%9E%91%EC%97%85%EC%A0%84.md) |
| **콤보-작업전** | [자료 폴더](history/%EC%BD%A4%EB%B3%B4-%EC%9E%91%EC%97%85%EC%A0%84) | [상세 설명](docs/versions/%EC%BD%A4%EB%B3%B4-%EC%9E%91%EC%97%85%EC%A0%84.md)<br>[전체 비교·범위](docs/revision-audit/%EC%BD%A4%EB%B3%B4-%EC%9E%91%EC%97%85%EC%A0%84.md) |
| **탭잔상-작업전** | [자료 폴더](history/%ED%83%AD%EC%9E%94%EC%83%81-%EC%9E%91%EC%97%85%EC%A0%84) | [상세 설명](docs/versions/%ED%83%AD%EC%9E%94%EC%83%81-%EC%9E%91%EC%97%85%EC%A0%84.md)<br>[전체 비교·범위](docs/revision-audit/%ED%83%AD%EC%9E%94%EC%83%81-%EC%9E%91%EC%97%85%EC%A0%84.md) |
| **호버대비-작업전** | [자료 폴더](history/%ED%98%B8%EB%B2%84%EB%8C%80%EB%B9%84-%EC%9E%91%EC%97%85%EC%A0%84) | [상세 설명](docs/versions/%ED%98%B8%EB%B2%84%EB%8C%80%EB%B9%84-%EC%9E%91%EC%97%85%EC%A0%84.md)<br>[전체 비교·범위](docs/revision-audit/%ED%98%B8%EB%B2%84%EB%8C%80%EB%B9%84-%EC%9E%91%EC%97%85%EC%A0%84.md) |
| **내부모션-작업전** | [자료 폴더](history/%EB%82%B4%EB%B6%80%EB%AA%A8%EC%85%98-%EC%9E%91%EC%97%85%EC%A0%84) | [상세 설명](docs/versions/%EB%82%B4%EB%B6%80%EB%AA%A8%EC%85%98-%EC%9E%91%EC%97%85%EC%A0%84.md)<br>[전체 비교·범위](docs/revision-audit/%EB%82%B4%EB%B6%80%EB%AA%A8%EC%85%98-%EC%9E%91%EC%97%85%EC%A0%84.md) |
| **최종** | [폴더](소스/) | [설명](docs/versions/최종.md)<br>[전체 비교](docs/revision-audit/최종.md) |
| **현행소스** | 원격 726 기준: [자료 폴더](%EC%86%8C%EC%8A%A4)<br>현재 후보: [폴더](소스/) | 원격 726 기준: [상세 설명](docs/revision-audit/%ED%98%84%ED%96%89%EC%86%8C%EC%8A%A4.md)<br>현재 후보: [설명](docs/revision-audit/현행소스.md)<br>원격 726 기준: [전체 비교·범위](docs/revision-audit/%ED%98%84%ED%96%89%EC%86%8C%EC%8A%A4.md)<br>현재 후보: [전체 비교](docs/revision-audit/현행소스.md) |
| **고유 작업 코드·문서** | [자료 폴더](%EB%B3%B4%EC%A1%B4%EC%9E%90%EB%A3%8C/%EC%9E%91%EC%97%85%EC%86%8C%EC%8A%A4) | [상세 설명](docs/SOURCE_MATERIALS.md)<br>[전체 비교·범위](docs/2026-11-02_%EA%B3%B5%EA%B0%9C%EB%B0%98%EC%98%81%EC%9E%AC%EA%B0%9C%EA%B2%80%EC%A6%9D.md) |

<!-- flipring-supported-input -->
<a name="-hwphwpx-지원-범위"></a>

## HWP·HWPX 지원 범위

1.11.0은 대표 Office·ODF와 읽기 가능한 HWP·HWPX 입력의 변환 경로를 제공합니다.

HWP·HWPX를 PDF·Word 등으로 읽는 경로는 격리 프로필의 확장 기능을 사용합니다.

DOCX·TXT·HWP5·HWPX에서 HWP·HWPX로 새로 저장할 때는 앱에 포함된 별도 처리기를 사용하며, 단순 문단·굵게·기울임·병합하지 않은 직사각형 표·PNG/JPEG 그림으로 범위를 제한합니다.

지원하지 않는 복잡한 구조는 내용을 버린 채 성공으로 처리하지 않고 거부합니다.

HWP5 쓰기는 실험적이며 글꼴·쪽 배치의 완전한 재현과 독립 뷰어의 시각적 동등성을 보장하지 않습니다.

HWP 5 문서와 HWPX의 실제 검사 범위, 지원하지 않는 초기 Excel 2007 Beta2 XLSB, 외부 도구·암호·서식 제한을 [문서 지원 안내](소스/1.10-문서지원안내.md)와 [문서51 독립 검사 요약](docs/검증/문서51_독립검사_요약.json)에서 확인합니다.

<!-- flipring-previous-support-726 -->
<details>
<summary><strong>이전 공개 기준의 HWP·HWPX 판별 기록</strong></summary>

다음 문단은 [고정 커밋726의 공개 소스](https://github.com/PUVKID/FlipRing-File-Converter-Project/blob/7263d0da863ca4cad903130b86dd0446ece2a258/%EC%86%8C%EC%8A%A4/engine.py)를 확인한 당시의 판별 기록입니다.

인용문의 “현행”과 “현재”는 그 커밋의 상태를 뜻합니다.

1.11.0 당시 지원 범위는 위의 1.11.0 안내에 있습니다.

현행 `소스/engine.py`의 `TABLE`에는 HWP·HWPX가 없습니다. `classify()`는 목록 밖 확장자를 지원하지 않는 파일로 거부하므로 현재 HWP·HWPX →PDF는 지원하지 않습니다. LibreOffice 설치만으로 해당 입력이 이 앱에 연결되는 것은 아닙니다.

입력 분류 코드의 직접 확인이며 실제 HWP 문서 변환 시험은 실행하지 않았습니다.

</details>

<a name="️-차수별-화면과-검증-이미지"></a>

### 차수별 화면과 검증 이미지

[원문 이미지·차수별 출처·파일 해시](docs/IMAGE_MATERIALS.md)에서 화면과 합성 테스트 입력을 확인할 수 있습니다.
