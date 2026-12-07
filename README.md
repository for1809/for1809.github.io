# 이상민 포트폴리오

https://for1809.github.io 에 게시되는 개인 포트폴리오입니다. [al-folio](https://github.com/alshedivat/al-folio) 테마(MIT 라이선스)를 씁니다.
main 브랜치에 push하면 GitHub Actions(`.github/workflows/deploy.yml`)가 Jekyll로 빌드해 `gh-pages` 브랜치에 올리고, 몇 분 뒤 사이트에 반영됩니다.

## 구조

설계와 내용 규칙은 `docs/DESIGN.md`에 있습니다. 영어가 기본이고 한국어 쪽은 `/ko/` 아래에 있습니다.

| 경로 | 내용 |
| --- | --- |
| `_pages/about.md` | 첫 화면 `/` (영어). 연구 분야, News, Selected publications |
| `_pages/ko.md` | 한국어 첫 화면 `/ko/` |
| `_pages/publications.md` | 논문과 학회 발표 `/publications/` |
| `_pages/projects.md` | 영어 프로젝트 목록 `/projects/` (Competition, Coursework) |
| `_pages/ko_projects.md` | 한국어 프로젝트 목록 `/ko/projects/` (대회, 수업) |
| `_pages/cv.md`, `_data/cv.yml` | CV `/cv/` |
| `_data/socials.yml` | 연락처 아이콘(학교 메일, GitHub) |
| `_projects/` | 프로젝트 한 건에 영어(`en_1_rebook.md`, `/projects/rebook/`)와 한국어(`1_rebook.md`, `/ko/projects/rebook/`) 파일 |
| `assets/img/<이름>/` | 프로젝트 그림 |
| `templates/project.md` | 새 프로젝트 파일의 빈 틀 |

## 새 프로젝트 추가하기

1. `templates/project.md`를 `_projects/en_3_<이름>.md`(영어, `permalink: /projects/<이름>/`, 영어 분류)와 `_projects/3_<이름>.md`(한국어, `permalink: /ko/projects/<이름>/`, 한국어 분류)로 만듭니다. `importance`는 목록 순서입니다.
2. 그림을 `assets/img/<이름>/`에 넣습니다.
3. 새 분류(Research와 연구, Club과 동아리 등)를 쓰면 `_pages/projects.md`와 `_pages/ko_projects.md`의 `display_categories`에 추가합니다.
4. `_data/cv.yml`의 Projects에 한 줄 추가하고, 발표나 수상이면 About과 한국어 첫 화면의 News에도 추가합니다.

## 프로젝트가 끝날 때마다 남길 것

1. 한 줄 요약: 무엇을 왜 했나
2. 맥락: 기간, 수업이나 대회, 팀 규모와 내 역할
3. 문제: 누가 어떤 판단을 못 하고 있었나
4. 내가 한 일: 내가 직접 정하고 만든 것 (팀원이나 AI가 한 일과 구분)
5. 결과 수치: 사전에 정한 기준과 함께. 미달한 수치도 그대로
6. 아쉬웠던 점: 다음에 다르게 할 점
7. 링크와 그림: 저장소, 데모, 보고서, 대표 그림 2~3장
