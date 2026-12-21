---
title: "AI 코딩 에이전트 변경 영향 분석: GitNexus CLI 1.6.12 실측"
date: 2026-12-21
author: 한준구(코난쌤)
description: "GitNexus CLI 1.6.12로 작은 Python 저장소를 색인하고 context, impact, detect-changes를 실행해 변경 영향 범위와 검색 기능의 제한을 확인했습니다."
tags: [AI 코딩 에이전트, GitNexus, 코드 분석, 지식 그래프, 개발 도구]
draft: true
refactor_hub: coding-agents-05
refactor_status: queued
---

## 한눈에 보는 결론

- GitNexus 1.6.12로 함수 하나의 상위 호출 범위를 조회하니 <span style="background-color: #fff59d"><strong>영향 심볼 4개를 깊이 3까지</strong></span> 찾았습니다. 직접 호출자, 진입 함수, 테스트가 구분됐습니다.
- 코드 3줄을 고친 뒤 `detect-changes`를 실행하자 변경 함수 1개와 실행 흐름 1개를 연결했습니다. <span style="background-color: #fff59d"><strong>Git diff를 함수와 실행 흐름 단위로 읽는 데 쓸 만했습니다.</strong></span>
- 여섯 파일짜리 저장소 색인은 벽시계 9.11초였고, 18개 노드와 34개 엣지, 실행 흐름 3개가 생겼습니다.
- 같은 실행에서 `query`는 결과가 0개였습니다. LadybugDB의 FTS 확장 다운로드가 HTTP 404로 실패해 키워드 검색이 비활성화됐기 때문입니다.
- 따라서 설치 직후에는 `doctor`, `context`, `impact`, `detect-changes`를 따로 확인해야 합니다. <span style="background-color: #fff59d"><strong>색인 성공만으로 모든 검색 기능이 준비됐다고 판단하면 안 됩니다.</strong></span>

기준일은 2026년 12월 21일입니다. macOS arm64, Node.js 24.11.1에서 npm의 GitNexus 1.6.12를 버전 고정해 실행했습니다.

## 무엇을 확인했나

GitNexus는 저장소의 파일, 함수, 호출 관계와 실행 흐름을 그래프로 색인하는 도구입니다. 공식 CLI 문서에는 `query`, `context`, `impact`, `detect-changes`가 MCP 도구와 같은 기능을 터미널에서 제공한다고 적혀 있습니다.

이번 확인은 모델 성능 평가가 아닙니다. 코딩 에이전트가 수정 전에 호출 범위를 찾고, 수정 뒤에는 Git diff가 닿는 실행 흐름을 확인할 수 있는지 봤습니다.

제가 만든 Python 저장소는 애플리케이션 파일 5개와 테스트 파일 1개로 구성했습니다. `checkout`이 `process_order`를 부르고, 그 함수가 가격·재고·알림 함수를 호출하는 구조입니다.

측정 순서는 다음과 같습니다.

1. 기준 코드를 Git에 커밋했습니다.
2. `analyze --index-only`로 문서나 스킬 파일을 만들지 않고 그래프만 색인했습니다.
3. `apply_discount` 함수에 `context`와 상위 방향 `impact`를 실행했습니다.
4. 할인 상한을 넣어 `pricing.py`를 3줄 수정했습니다.
5. 재색인 전에 `detect-changes --scope unstaged`와 `status`를 실행했습니다.
6. `doctor`와 `query`로 검색 확장 상태도 확인했습니다.

## 방법 비교

| 명령 | 입력 | 이번 실행에서 확인한 것 | 사용 시점 |
|---|---|---|---|
| `analyze` | 저장소 경로 | 18노드, 34엣지, 흐름 3개 | 처음 색인하거나 갱신할 때 |
| `context` | 심볼 이름과 파일 | 직접 호출자 1개, 관련 흐름 1개 | 함수 주변 관계를 좁게 볼 때 |
| `impact` | 심볼, 방향, 깊이 | 상위 영향 심볼 4개 | 수정 전 영향 범위를 볼 때 |
| `detect-changes` | Git diff 범위 | 변경 함수 1개, 영향 흐름 1개 | 수정 뒤 검토 범위를 잡을 때 |
| `status` | 현재 저장소 | 변경 파일 1개, stale 상태 | 재색인이 필요한지 볼 때 |
| `query` | 자연어 검색어 | FTS 미설치로 결과 0개 | 확장이 정상일 때 넓게 찾을 때 |

`context`와 `impact`는 이름이 비슷해도 출력 목적이 달랐습니다. `context`는 선택한 함수의 바로 주변 관계를 보여 줬구요. `impact`는 깊이별 상위 호출자를 따라가며 영향 범위를 셌습니다.

`detect-changes`는 작업 트리의 diff가 출발점입니다. 인덱스가 이전 커밋을 가리키는 상태에서 변경된 줄을 기존 심볼과 실행 흐름에 연결했습니다.

## 실행 명령과 결과

전역 설치를 바꾸지 않도록 모든 명령에서 npm 버전을 고정했습니다.

```bash
npx -y gitnexus@1.6.12 --version
npx -y gitnexus@1.6.12 analyze --index-only --workers 2
```

첫 `npx` 다운로드를 포함한 전체 벽시계는 9.11초였습니다. 분석기 자체가 출력한 저장소 색인 시간은 3.4초였습니다.

```text
Repository indexed successfully (3.4s)
18 nodes | 34 edges | 1 clusters | 3 flows
real 9.11
```

`--index-only`를 쓴 이유는 실습 저장소에 `AGENTS.md`, `CLAUDE.md`, 에이전트 스킬을 주입하지 않기 위해서입니다. 공식 도움말도 이 옵션을 파일 주입을 생략하는 순수 색인 모드로 설명합니다.

다음으로 할인 함수의 주변 관계를 확인했습니다.

```bash
npx -y gitnexus@1.6.12 context apply_discount --file pricing.py
```

결과에는 `process_order`가 직접 호출자로 나왔습니다. `Checkout → Apply_discount`라는 3단계 실행 흐름도 같이 표시됐습니다.

상위 호출 범위는 깊이 3, 테스트 포함으로 조회했습니다.

```bash
npx -y gitnexus@1.6.12 impact apply_discount \
  --file pricing.py \
  --direction upstream \
  --depth 3 \
  --include-tests
```

<span style="background-color: #fff59d"><strong>깊이 1에는 `process_order` 1개</strong></span>가 나왔습니다. 깊이 2에는 앱의 `checkout` 함수와 테스트의 `test_discounted_total`이 잡혔구요. 깊이 3에는 `app.py` 파일 노드가 나왔습니다.

![GitNexus impact가 찾은 상위 호출 영향 범위](../media/gitnexus-cli-change-impact-2026/impact-radius.png)
*그림 1. 제가 만든 여섯 파일 Python 저장소에서 `apply_discount`의 상위 영향 범위를 다시 그렸습니다.*

출력의 전체 영향 심볼은 4개, 직접 영향은 1개였습니다. 영향받는 실행 흐름과 모듈은 각각 1개였고 위험도는 `LOW`였습니다.

그다음 할인액을 최대 50으로 제한하도록 함수 내부를 3줄 바꿨습니다. 테스트는 `PYTHONPATH=.`로 실행해 1개가 통과했습니다.

```bash
npx -y gitnexus@1.6.12 detect-changes --scope unstaged
```

결과는 변경 파일 1개, 변경 심볼 1개, 영향 실행 흐름 1개였습니다. 위험도는 `medium`이었습니다.

```text
Changes: 1 files, 1 symbols
Affected processes: 1
Risk level: medium

Function apply_discount → pricing.py
Checkout → Apply_discount (3 steps)
```

이 결과는 수정 전 `impact`의 `LOW`와 같은 척도로 읽으면 곤란합니다. 두 명령은 입력과 요약 방식이 다릅니다. 이번 글에서는 각 명령이 출력한 값을 그대로 기록하고 상대 비교는 하지 않았습니다.

## 검색 기능에서 막힌 지점

색인은 성공했지만 FTS(전문 검색) 확장은 준비되지 않았습니다. 분석 중 LadybugDB 확장 서버의 macOS arm64 경로가 HTTP 404를 반환했습니다.

`query "discount checkout"`은 오류로 종료되지는 않았지만 결과 배열이 비었습니다. 경고에는 키워드 검색이 저하됐다고 표시됐습니다.

```text
processes: []
definitions: []
warning: FTS extension failed to load — keyword search degraded
```

`gitnexus doctor`도 같은 상태를 확인했습니다. 그래프 저장소는 사용 가능했고, FTS와 VECTOR 확장은 사용할 수 없었습니다. 임베딩은 만들지 않았으므로 의미 검색도 이번 범위에 넣지 않았습니다.

![GitNexus CLI 기능별 실행 결과](../media/gitnexus-cli-change-impact-2026/run-results.png)
*그림 2. 같은 로컬 실행에서 성공한 그래프 명령과 저하된 검색 명령을 제가 측정한 값으로 정리했습니다.*

여기서 중요한 부분은 <span style="background-color: #fff59d"><strong>`analyze`의 성공과 `query`의 준비 상태가 별개</strong></span>라는 점입니다. 설치 확인 절차에 `doctor`와 실제 검색 한 번을 넣어야 합니다.

## 언제 무엇을 쓰나

함수 하나를 고치기 전에는 `context`로 직접 관계를 보고 `impact --direction upstream`으로 호출자를 넓혀 보면 됩니다. 이름이 흔하면 이번처럼 `--file`을 함께 줘야 엉뚱한 심볼을 고르지 않습니다.

수정 뒤에는 `detect-changes --scope unstaged`가 편했습니다. 변경 줄을 함수 이름과 실행 흐름으로 바꿔 주므로 어떤 테스트와 검토자를 붙일지 정하는 입력으로 쓸 수 있습니다.

인덱스 상태는 `status`로 따로 보세요. 이번에는 커밋 해시는 같았지만 작업 트리에서 `pricing.py`가 바뀌어 <span style="background-color: #fff59d"><strong>`stale`과 변경 파일 1개</strong></span>가 표시됐습니다.

자연어 검색이 필요하면 먼저 `doctor`에서 FTS 상태를 확인해야 합니다. 이번 환경처럼 확장 다운로드가 막히면 `context`와 `impact`는 작동해도 `query` 결과는 비어 있을 수 있습니다.

상용 저장소에 적용하기 전에는 라이선스도 확인해야 합니다. npm 메타데이터와 저장소의 라이선스는 PolyForm Noncommercial 1.0.0으로 표시됩니다. 회사 사용은 라이선스 조건을 별도로 검토해야 합니다.

## 제가 직접 확인한 것

제가 직접 만든 저장소를 기준 커밋으로 고정하고 GitNexus 1.6.12를 실행했습니다. 앱 파일 5개와 테스트 1개를 색인했고, 원본 GitNexus 저장소의 최신 커밋과 CLI 문서도 내려받아 확인했습니다.

`analyze` 뒤에는 노드·엣지·클러스터·흐름 수를 기록했습니다. `context`와 `impact`의 JSON 출력에서 함수 UID, 파일 경로, 깊이별 심볼 수를 다시 셌습니다.

할인 함수는 제가 직접 수정했습니다. 재색인 전에 테스트를 실행하고 `detect-changes`가 변경 함수와 실행 흐름을 찾는지 확인했구요. `status`가 stale로 바뀌는 것도 봤습니다.

FTS 실패도 숨기지 않았습니다. 분석 로그, `query` 경고, `doctor` 출력을 함께 대조했습니다. <span style="background-color: #fff59d"><strong>그래프 관계 조회는 됐지만 키워드 검색은 재현하지 못했습니다.</strong></span>

그림 두 장은 외부 화면을 가져오지 않았습니다. 그림 1은 `impact` JSON을 바탕으로 다시 그렸고, 그림 2는 이번 실행에서 측정한 시간과 결과 수를 옮겼습니다.

## 한계와 반론

- **저장소가 작습니다.** 여섯 파일 결과라 수천 파일 저장소의 색인 시간과 메모리를 설명하지 못합니다.
- **한 번 실행했습니다.** 9.11초는 npm 캐시와 현재 기기 상태를 포함한 단일 측정값입니다.
- **언어는 Python 하나입니다.** JavaScript, Java, Go의 동적 호출과 프레임워크 연결 정확도는 확인하지 않았습니다.
- **영향 분석의 정답률을 평가하지 않았습니다.** 만든 호출 관계가 모두 잡혔는지만 봤고, 오탐·누락 표본을 따로 설계하지 않았습니다.
- **FTS를 복구하지 못했습니다.** 공식 안내의 `--repair-fts` 경로는 확인했지만 이번 다운로드 URL이 404여서 검색 품질을 재지 못했습니다.
- **MCP 연결은 실행하지 않았습니다.** CLI 명령의 출력만 봤습니다. Codex나 Claude Code가 도구를 적절한 시점에 호출하는지는 별도 문제입니다.
- **라이선스 해석을 제공하지 않습니다.** 메타데이터의 라이선스 식별자를 확인했을 뿐, 특정 회사 사용이 허용되는지 판단하지 않았습니다.

## 적용 규칙

1. `npx -y gitnexus@<version>`처럼 버전을 고정하고 `doctor` 결과를 실행 로그에 남기세요.
2. 저장소를 건드리지 않는 첫 확인에는 `analyze --index-only`를 쓰세요.
3. 수정 전에는 `context`와 상위 방향 `impact`를 함께 실행하세요. 흔한 함수명에는 `--file`이나 UID를 붙이세요.
4. 수정 뒤에는 `detect-changes`와 실제 테스트를 같이 보세요. 그래프 결과만으로 테스트를 생략하지 마세요.
5. `status`가 stale이면 에이전트에 이전 인덱스라는 사실을 알리고, 다음 작업 전에 재색인하세요.
6. `query` 결과가 비었을 때 코드에 관련 내용이 없다고 결론 내리지 마세요. <span style="background-color: #fff59d"><strong>FTS와 VECTOR 확장 상태부터 확인하세요.</strong></span>
7. CI에는 색인 성공, 확장 상태, 영향 분석 출력을 별도 단계로 저장하세요. 한 종료 코드에 세 상태를 합치지 마세요.
8. 상용 환경에 설치하기 전 저장소와 npm의 현재 라이선스 조건을 검토하세요.

## 자주 묻는 질문

**GitNexus는 임베딩 없이도 쓸 수 있나요?** 이번 실행에서는 임베딩을 만들지 않았지만 `context`, `impact`, `detect-changes`는 작동했습니다. 자연어 검색 범위와 품질은 별도로 확인해야 합니다.

**`detect-changes`가 테스트도 실행하나요?** 아닙니다. Git diff를 심볼과 실행 흐름에 연결합니다. 이번 테스트는 제가 Python으로 따로 실행했습니다.

**색인 성공이면 `query`도 바로 되나요?** 이번 환경에서는 아니었습니다. 그래프 색인은 성공했지만 FTS 확장이 없어 키워드 검색 결과가 비었습니다.

**MCP 설정 전에 무엇을 확인하면 되나요?** 고정 버전의 `doctor`, 작은 저장소의 `analyze --index-only`, 대표 함수의 `context`와 `impact`, 실제 검색 한 번을 먼저 권합니다.

## 참고 자료

1. [GitNexus 공식 저장소](https://github.com/abhigyanpatwari/GitNexus)
2. [GitNexus CLI 공식 문서](https://github.com/abhigyanpatwari/GitNexus/blob/main/docs/cli-reference.md)
3. [GitNexus MCP 공식 문서](https://github.com/abhigyanpatwari/GitNexus/blob/main/docs/mcp-reference.md)
4. [GitNexus 에디터 설정 문서](https://github.com/abhigyanpatwari/GitNexus/blob/main/docs/editor-setup.md)
5. [GitNexus npm 패키지](https://www.npmjs.com/package/gitnexus/v/1.6.12)
6. [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/)

이 글은 제가 여러 자료를 비교·정리하고 일부는 에이전트를 활용해 실행하고 확인한 내용으로 발행하였습니다.
