<div align="center">

# skala-intro

**SKALA 과정 첫 Git 실습 저장소 「Hello SKALA」**

로컬에서 커밋해 push하고, GitHub 웹에서 만든 커밋을 로컬로 가져오는 연습 기록

<img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">
<img alt="GitHub" src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white">
<img alt="HTML" src="https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white">

[소개](#소개) · [커밋 기록](#커밋-기록) · [저장소 구조](#저장소-구조) · [시작하기](#시작하기)

</div>

## 소개

SKALA 실습에서 Git과 GitHub 사용법을 익히려고 만든 저장소다. 파일을 만들어 커밋하고 push하는 과정과, GitHub 웹에서 만든 커밋을 로컬로 가져오는 과정을 연습했다. 첫 커밋 메시지는 「First release of Hello SKALA」다.

> [!NOTE]
> - 웹 페이지나 프로그램은 들어 있지 않다. `index.html`에는 커밋 테스트용 주석 한 줄만 있고 `index2.html`은 빈 파일이다. 이 문서를 쓰기 전에는 `readme.md`도 주석 한 줄뿐이었다.
> - 실습 기록을 남겨 둔 저장소라 실행하거나 배포할 것은 없다.

## 커밋 기록

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/commits-dark.png">
  <img src="docs/images/commits.png" alt="main 브랜치 커밋 5건. 7월 14일 로컬에서 만든 커밋 세 건과 GitHub 웹에서 만든 커밋 한 건, 11월 17일 .gitignore 커밋" width="100%">
</picture>

| 커밋 | 변경 내용 |
| --- | --- |
| `3e35de1` First release of Hello SKALA | 빈 `index.html`과 `readme.md`를 만들어 첫 커밋을 올렸다 |
| `763aaaf` second | 빈 `index2.html`을 더했다 |
| `89eac6c` INDEX.HTML 문서 수정 | `index.html`에 커밋 테스트용 주석 한 줄을 넣었다 |
| `b4c2186` READ.ME 커밋테스트(리모트 -> 로컬) | GitHub 웹에서 `readme.md`에 주석 한 줄을 넣었다. 그래서 커미터가 `GitHub`로 기록돼 있다. 커밋 메시지에 적은 것처럼 원격 저장소의 변경을 로컬로 가져오는 연습용 커밋이다 |
| `dc2f925` chore: .gitignore 추가 | macOS의 `.DS_Store`를 커밋에서 제외하는 `.gitignore`를 더했다 |

- main 브랜치 git 기록으로 그렸다(2026-12-06, 커밋 `dc2f925` 기준). 이 시점까지 커밋은 5건이고 브랜치는 main 하나다.
- 시각은 한국 시간이다. 앞의 네 커밋은 `-0700` 시간대로 기록돼 있어 한국 시간으로 바꿨다.

## 저장소 구조

| 파일 | 내용 |
| --- | --- |
| `index.html` | 커밋 테스트용 HTML 주석 한 줄 |
| `index2.html` | 빈 파일 |
| `readme.md` | 이 문서 |
| `docs/images/` | README 그림. 원본 HTML은 `docs/images/diagrams/`에 있다 |
| `.gitignore` | `.DS_Store` 제외 |

## 시작하기

```bash
git clone https://github.com/SangMyeong5426/skala-intro.git
cd skala-intro
git log --oneline
```

설치할 것은 없다. 위 그림에 나온 커밋을 `git log`로 볼 수 있다.
