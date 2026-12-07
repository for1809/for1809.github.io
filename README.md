# 이상민 포트폴리오

https://for1809.github.io 에 게시되는 개인 포트폴리오입니다. [al-folio](https://github.com/alshedivat/al-folio) 테마(MIT 라이선스)를 씁니다.
main 브랜치에 push하면 GitHub Actions(`.github/workflows/deploy.yml`)가 Jekyll로 빌드해 `gh-pages` 브랜치에 올리고, 몇 분 뒤 사이트에 반영됩니다.

## 구조

| 경로 | 내용 |
| --- | --- |
| `_pages/about.md` | 첫 화면(한국어 소개, 최근 프로젝트, 주로 쓰는 것) |
| `_pages/projects.md` | 한국어 프로젝트 목록. `display_categories`에 있는 분류(대회, 수업)만 보입니다 |
| `_pages/en.md` | 영어 소개와 영어 프로젝트 목록(Competition, Coursework) |
| `_projects/` | 프로젝트 한 건에 파일 하나. 한국어(`1_rebook.md`)와 영어(`en_1_rebook.md`)를 짝으로 둡니다 |
| `assets/img/<이름>/` | 프로젝트 그림 |
| `templates/project.md` | 새 프로젝트 파일의 빈 틀 |
| `_config.yml` | 이름, 주소, 기능 설정 |

## 새 프로젝트 추가하기

1. `templates/project.md`를 `_projects/3_<이름>.md`로 복사하고 채웁니다. `category`는 한국어 분류(대회, 수업 등), `importance`는 목록 순서입니다.
2. 영어판을 `_projects/en_3_<이름>.md`로 만들고 `category`를 영어 분류(Competition, Coursework 등)로 둡니다.
3. 그림을 `assets/img/<이름>/`에 넣습니다.
4. 새 분류를 만들었다면 `_pages/projects.md`와 `_pages/en.md`의 `display_categories`에 추가합니다.
5. `_pages/about.md`의 "최근 프로젝트"에 한 줄 추가하고 commit, push 합니다.

## 프로젝트가 끝날 때마다 남길 것

1. 한 줄 요약: 무엇을 왜 했나
2. 맥락: 기간, 수업이나 대회, 팀 규모와 내 역할
3. 문제: 누가 어떤 판단을 못 하고 있었나
4. 내가 한 일: 내가 직접 정하고 만든 것 (팀원이나 AI가 한 일과 구분)
5. 결과 수치: 사전에 정한 기준과 함께. 미달한 수치도 그대로
6. 아쉬웠던 점: 다음에 다르게 할 점
7. 링크와 그림: 저장소, 데모, 보고서, 대표 그림 2~3장
