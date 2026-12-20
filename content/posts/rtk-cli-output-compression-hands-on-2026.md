---
title: "AI 코딩 에이전트 셸 출력 줄이기: RTK 1.3 실측과 복구 방법"
date: 2026-12-14
author: 한준구(코난쌤)
description: "RTK 1.3.0으로 git, JSON, 검색, 실패 테스트 출력을 직접 비교해 어디서 줄고 어디서 그대로인지, 종료 코드와 원문 복구까지 확인했습니다."
tags: [AI 코딩 에이전트, RTK, CLI, 컨텍스트 관리, 개발 도구]
draft: true
refactor_hub: dev-tools-01
refactor_status: queued
---

## 한눈에 보는 결론

- RTK 1.3.0을 같은 로컬 저장소에서 비교하니 JSON 출력은 28,046바이트에서 208바이트로, 실패 테스트는 1,616바이트에서 185바이트로 줄었습니다. <span style="background-color: #fff59d"><strong>각각 99.3%, 88.6% 감소</strong></span>였습니다.
- `git status`와 `git diff`는 30.2%, 31.5% 줄었습니다. 파일이 많아도 전부 숨기지는 않았구요. 무엇이 바뀌었는지 확인할 경로는 남았습니다.
- `rg TODO src`는 6,153바이트가 그대로였습니다. <span style="background-color: #fff59d"><strong>RTK를 붙였다고 모든 명령이 줄어드는 것은 아닙니다.</strong></span>
- 실패 테스트는 원문 대신 마지막 요약과 `rtk recall` 명령을 보여 줬습니다. 셸 종료 코드는 원본과 같은 1이었습니다.
- 공식 수치는 명령 출력에 대한 추정치입니다. `bytes / 4`로 계산하므로 <span style="background-color: #fff59d"><strong>출력 90% 감소를 전체 API 비용 90% 감소로 읽으면 안 됩니다.</strong></span>

기준일은 2026년 12월 14일입니다. macOS에서 Homebrew stable인 RTK 1.3.0을 썼고, 외부 API와 자격 증명은 사용하지 않았습니다.

## 무엇을 비교했나

RTK는 셸 명령 결과를 AI 코딩 에이전트가 읽기 전에 줄이는 CLI 프록시입니다. 이번에는 작은 합성 저장소를 만들고 원본 명령과 RTK 명령을 같은 입력으로 실행했습니다.

1. **작업 트리:** 수정 파일 40개와 추적하지 않는 파일 25개를 `git status`로 봤습니다.
2. **코드 변경:** 40개 파일에 한 줄씩 추가한 뒤 `git diff`를 비교했습니다.
3. **구조화 데이터:** 120개 레코드가 든 28KB JSON을 `cat`과 `rtk json`으로 읽었습니다.
4. **검색:** 60개 파일에 하나씩 넣은 `TODO`를 `rg`와 `rtk rg`로 찾았습니다.
5. **실패 테스트:** Python `unittest` 다섯 개 중 두 개가 실패하도록 만들고 출력과 종료 코드를 확인했습니다.

측정값은 리디렉션한 출력 파일의 바이트 수로 정했습니다. ANSI 색상과 터미널 폭에 따른 차이를 줄이기 위한 선택입니다.

## 방법 비교

| 작업 | 원본 출력 | RTK 1.3.0 | 감소율 | 종료 코드·내용 |
|---|---:|---:|---:|---|
| `git status` | 2,210B | 1,542B | 30.2% | 둘 다 0, 파일 경로 유지 |
| `git diff` | 10,826B | 7,418B | 31.5% | 둘 다 0, 변경 줄 유지 |
| 120개 JSON | 28,046B | 208B | 99.3% | 둘 다 0, 구조·대표값 요약 |
| `rg TODO src` | 6,153B | 6,153B | 0.0% | 둘 다 0, 60건 전부 출력 |
| 실패 테스트 | 1,616B | 185B | 88.6% | 둘 다 1, RTK는 복구 명령 제공 |

![RTK 명령별 출력 바이트 비교](../media/rtk-cli-output-compression-hands-on-2026/rtk-output-bytes-comparison.png)
*그림 1. 같은 합성 저장소에서 원본과 RTK 1.3.0 출력 파일 크기를 직접 잰 결과입니다.*

이 표에서 가장 큰 차이는 JSON과 실패 테스트였습니다. `git` 출력은 줄었지만 경로가 많아서 수천 바이트가 남았고, 검색은 줄지 않았습니다. <span style="background-color: #fff59d"><strong>명령 종류와 출력 모양에 따라 절감 폭이 0%에서 99.3%까지 벌어졌습니다.</strong></span>

## 실행 환경과 명령

처음 확인했을 때 이 컴퓨터에는 RTK 0.34.3이 설치돼 있었습니다. `brew info rtk`에서 stable 1.3.0이 보였고, 공식 릴리스도 2026년 11월 30일의 v1.3.0을 가리켰습니다.

실행 전에 Homebrew로 1.3.0까지 올렸습니다. 오래된 버전과 최신 문서를 섞어 쓰지 않기 위해서였어요.

~~~bash
brew upgrade rtk
rtk --version
~~~

~~~text
rtk 1.3.0
~~~

공식 저장소도 샌드박스에 얕게 클론했고, v1.3.0 릴리스 페이지와 README의 측정 설명을 읽었습니다. README는 절감률을 명령 출력 바이트 기준으로 설명하며 절대 토큰 수는 `bytes / 4` 추정이라고 적고 있습니다.

자동 훅은 설치하지 않았습니다. 대신 어떤 파일이 바뀌는지 `--dry-run`으로 확인했습니다.

~~~bash
rtk init -g --dry-run
~~~

~~~text
[dry-run] would create RTK.md: ~/.claude/RTK.md
[dry-run] would add @RTK.md reference to CLAUDE.md
[dry-run] would patch settings.json (PreToolUse, matcher "Bash")
[dry-run] Nothing written.
~~~

전역 설정을 건드리지 않고 수동으로 `rtk git status`, `rtk json`, `rtk test`를 호출했습니다. 이번 결과는 필터 자체의 출력을 비교하며 훅의 명령 재작성률은 포함하지 않습니다.

## 실행 결과

`git status` 원본은 수정 파일과 추적하지 않는 파일을 설명 문구와 함께 길게 출력했습니다. RTK는 설명 문구를 빼고 상태 기호와 경로를 남겼습니다.

~~~bash
git status > raw-status.txt
rtk git status > rtk-status.txt
wc -c raw-status.txt rtk-status.txt
~~~

~~~text
2210 raw-status.txt
1542 rtk-status.txt
~~~

1.3.0에서는 수정된 40개와 추적되지 않은 27개 경로가 모두 보였습니다. 예전 버전에서처럼 앞부분 몇 개만 보여 주고 나머지를 숫자로 접는 결과는 아니었습니다. 경로를 실제 수정 대상으로 쓰는 에이전트라면 이 동작이 더 보수적입니다.

`git diff`는 10,826바이트에서 7,418바이트로 줄었습니다. 파일 헤더와 추가 줄은 남았고 주변 문맥이 줄었습니다. 변경량을 빠르게 보는 데는 쓸 만했지만, 이번처럼 모든 파일의 변경이 한 줄뿐이면 압축 여지가 크지 않았습니다.

JSON에서는 차이가 컸습니다.

~~~bash
cat sample.json > raw-json.txt
rtk json sample.json > rtk-json.txt
wc -c raw-json.txt rtk-json.txt
~~~

~~~text
28046 raw-json.txt
208 rtk-json.txt
~~~

RTK 출력은 배열 길이와 객체 구조, 일부 대표값을 13줄로 보여 줬습니다. 120개 레코드를 모두 읽는 집계 작업에는 부족합니다. 필드 구조를 먼저 확인하는 단계에는 맞았습니다. <span style="background-color: #fff59d"><strong>구조 확인용 출력과 값 전수 확인용 출력을 구분해야 합니다.</strong></span>

검색은 반대 사례였습니다.

~~~bash
rg TODO src > raw-grep.txt
rtk rg TODO src > rtk-grep.txt
~~~

두 파일은 모두 6,153바이트, 60줄이었습니다. 검색 결과가 한 파일당 한 줄이고 각 줄이 짧아 필터가 줄일 부분이 없었습니다. 이 경우 RTK는 원문을 그대로 내보냈습니다.

실패 테스트에서는 요약이 가장 강했습니다.

~~~bash
python3 -m unittest discover -s tests -v
rtk test python3 -m unittest discover -s tests -v
~~~

원본은 실패 두 건의 스택과 실제값·기대값 차이를 33줄로 출력했습니다. RTK는 마지막 요약과 원문을 다시 읽는 명령만 5줄로 남겼습니다.

![실패 테스트 원본과 RTK 출력 캡처](../media/rtk-cli-output-compression-hands-on-2026/rtk-failing-test-output-capture.png)
*그림 2. 두 명령 모두 종료 코드 1이었고, RTK 쪽은 상세 출력 대신 `rtk recall` 해시를 남겼습니다.*

~~~text
OUTPUT (last 5 lines):
  Ran 5 tests in 0.001s
  FAILED (failures=2)
[full output: rtk recall 9d7162252fb91ced]
~~~

여기서 주의할 점이 있습니다. 요약만으로는 어떤 단언이 실패했는지 알 수 없었습니다. 실패 원인을 고치려면 `rtk recall <hash>`로 원문을 다시 읽어야 합니다. 대신 <span style="background-color: #fff59d"><strong>원본과 RTK 모두 종료 코드 1을 보존했습니다.</strong></span>

## 언제 무엇을 쓰나

**큰 JSON의 구조를 먼저 볼 때** `rtk json`이 잘 맞았습니다. 이번에는 28KB가 208바이트로 줄었습니다. 전체 값을 계산하거나 특정 레코드를 검증할 때는 `jq`로 필요한 필드를 직접 고르는 편이 안전합니다.

**실패 여부를 먼저 보고 세부 로그는 필요할 때만 열 때** `rtk test`가 맞았습니다. 요약은 작았고 종료 코드도 보존됐습니다. 자동화는 코드 1에서 멈추고, 원인 분석 단계에서 `rtk recall`을 호출하면 됩니다.

**변경 파일 경로가 후속 작업의 입력일 때** `rtk git status`를 쓸 수 있습니다. 1.3.0은 이번 67개 경로를 모두 남겨 30.2%만 줄었습니다. 파일 수가 많으면 기대한 만큼 작아지지 않을 수 있어요.

**검색 결과가 이미 짧을 때** RTK를 거쳐도 이득이 없었습니다. 결과가 길거나 한 파일에 반복되는 경우는 달라질 수 있지만, 이번 60건에서는 0%였습니다.

**자동 훅을 켜기 전에는** `rtk init -g --dry-run`으로 변경 파일을 확인하세요. 이번 출력에서는 `RTK.md`, `CLAUDE.md`, Claude 설정, 전역 필터 템플릿이 대상이었습니다.

## 제가 직접 확인한 것

제가 직접 만든 저장소에는 TypeScript 파일 60개, JSON 레코드 120개, Python 테스트 5개를 넣었습니다. Git에는 기준 커밋을 만들고 40개 파일을 수정했으며 로그 파일 25개를 추가했습니다.

원본과 RTK 명령을 같은 작업 트리에서 차례로 실행했습니다. 출력은 별도 로그 파일로 저장해 바이트와 줄 수를 셌구요. 실패 테스트는 두 명령의 종료 코드도 따로 기록했습니다.

처음 설치돼 있던 0.34.3으로도 한 번 돌렸습니다. 그 뒤 Homebrew stable이 1.3.0인 것을 확인하고 업그레이드해 전부 다시 측정했습니다. 최종 표와 그림은 1.3.0 결과만 사용했습니다.

의외였던 건 검색 결과였습니다. 공식 설명만 보면 검색도 항상 압축될 것처럼 읽기 쉽지만, 이번 입력에서는 원본과 같았습니다. <span style="background-color: #fff59d"><strong>절감률은 도구 이름보다 실제 출력 형태를 보고 판단해야 했습니다.</strong></span>

또 하나는 실패 테스트의 정보량입니다. 88.6% 줄어든 대신 단언 차이는 첫 화면에서 사라졌습니다. 복구 명령이 있으니 정보가 없어지지는 않았지만, 에이전트가 그 명령을 실제로 실행해야 원인을 볼 수 있습니다.

## 한계와 반론

- **합성 저장소입니다.** 실제 모노레포의 긴 파일명, 바이너리, 서브모듈, 수천 개 변경에서는 절감률이 달라집니다.
- **명령별 한 번씩 측정했습니다.** 실행 시간 차이를 평가할 반복 횟수가 아니며, 이번 글은 출력 크기만 비교합니다.
- **바이트 수를 썼습니다.** 모델별 토크나이저를 돌리지 않았습니다. RTK 공식 통계도 `bytes / 4` 추정이므로 절대 토큰 수는 근삿값입니다.
- **테스트 요약은 원인을 숨겼습니다.** 종료 코드는 맞았지만 단언 차이를 보려면 `rtk recall`이 한 번 더 필요했습니다.
- **검색 입력이 단순합니다.** 60개 파일에 짧은 결과 한 줄씩이라 압축되지 않았습니다. 긴 줄이나 반복 결과에서는 다를 수 있습니다.
- **훅을 설치하지 않았습니다.** 실제 에이전트가 원본 명령을 얼마나 자주 RTK 명령으로 바꾸는지는 이번 측정 범위가 아닙니다.
- **전체 비용을 재지 않았습니다.** 모델 API의 입력·출력 토큰과 프롬프트 캐시 비용은 측정하지 않았습니다.

## 적용 규칙

1. 설치 후 `rtk --version`과 공식 stable 버전을 먼저 맞추세요. 이번 컴퓨터는 0.34.3에서 1.3.0으로 올려야 했습니다.
2. 훅 설치 전 `rtk init -g --dry-run`으로 바뀌는 전역 파일을 확인하세요.
3. `rtk gain`의 절감률은 명령 출력 지표로 읽으세요. 전체 모델 비용 절감률로 옮기지 마세요.
4. 실패 테스트는 종료 코드와 `rtk recall` 해시를 함께 보관하세요. 요약만 남기면 단언 차이가 빠질 수 있습니다.
5. JSON은 구조 탐색에 쓰고, 값 검증은 `jq`나 전용 스크립트로 필요한 필드만 다시 읽으세요.
6. 검색과 짧은 출력은 실제 바이트를 재 보세요. <span style="background-color: #fff59d"><strong>이번 `rtk rg`는 0% 절감이었습니다.</strong></span>
7. 팀에 적용하기 전 대표 명령 다섯 개를 골라 원본과 RTK 출력을 저장하고, 필요한 경로·오류·종료 코드가 남는지 확인하세요.

## 자주 묻는 질문

RTK를 설치하면 API 비용이 90% 줄어드나요? 그렇지 않습니다. 공식 문서의 최대 90%는 에이전트가 읽는 명령 출력에 대한 수치입니다. 전체 프롬프트, 대화 기록, 모델 출력 비용은 별도입니다.

실패 로그를 줄이면 원인을 놓치지 않나요? 첫 화면에서는 놓칠 수 있습니다. 이번 `rtk test`는 실패 요약과 `rtk recall` 명령을 남겼고 종료 코드 1을 보존했습니다. 원인 분석 단계에서 원문을 다시 읽어야 합니다.

모든 명령이 줄어드나요? 이번 결과에서는 그렇지 않았습니다. 이번 JSON과 테스트는 크게 줄었지만 `rtk rg`는 원본과 같은 6,153바이트였습니다.

자동 훅부터 설치해도 되나요? 먼저 `--dry-run`을 권합니다. 어떤 전역 설정과 지침 파일이 바뀌는지 확인한 뒤 적용하면 됩니다.

## 참고 자료

1. [RTK 공식 저장소](https://github.com/rtk-ai/rtk)
2. [RTK v1.3.0 릴리스](https://github.com/rtk-ai/rtk/releases/tag/v1.3.0)
3. [RTK 출력 절감 설명](https://github.com/rtk-ai/rtk/blob/master/docs/guide/resources/savings-explained.md)
4. [RTK 기능 문서](https://github.com/rtk-ai/rtk/blob/master/docs/usage/FEATURES.md)
5. [Homebrew RTK 패키지](https://formulae.brew.sh/formula/rtk)

이 글은 제가 여러 자료를 비교·정리하고 일부는 에이전트를 활용해 실행하고 확인한 내용으로 발행하였습니다.
