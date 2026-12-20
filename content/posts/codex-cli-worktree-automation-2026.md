---
title: "AI 코딩 에이전트 변경 격리하기: Codex CLI --worktree 자동화 실측"
date: 2026-12-16
author: 한준구(코난쌤)
description: "Codex CLI 0.177.4의 관리형 Git worktree, JSONL 이벤트, JSON Schema 출력을 한 번의 코드 수정 과제로 실행해 격리 범위와 자동화 비용을 확인했습니다."
tags: [AI 코딩 에이전트, Codex CLI, Git worktree, 자동화, 개발 도구]
draft: true
refactor_hub: coding-agents-06
refactor_status: queued
---

## 한눈에 보는 결론

- Codex CLI 0.177.4에 `--worktree`를 붙여 작은 수정 과제를 맡겼습니다. <span style="background-color: #fff59d"><strong>원본 저장소의 코드는 그대로였고, 변경 6줄은 관리형 worktree에만 생겼습니다.</strong></span>
- 에이전트는 명령을 4번 실행하고 파일을 2번 고쳤습니다. 첫 테스트는 실패했고, 오류 메시지를 바로잡은 뒤 테스트 2개를 통과시켰습니다. 전체 벽시계는 25.80초였습니다.
- `--json` 출력은 19줄짜리 JSONL이었습니다. 명령 실행, 파일 변경, 오류, 마지막 토큰 사용량을 이벤트로 나눠 읽을 수 있어 로그 파서에 넣기 편했습니다.
- `--output-schema`로 최종 답의 모양을 고정하니 <span style="background-color: #fff59d"><strong>`status`, `tests_passed`, `changed_files` 세 필드가 있는 JSON</strong></span>이 나왔습니다.
- 자동화에 바로 넣을 때는 격리만 보면 부족합니다. 이번 실행은 입력 108,660토큰을 썼고, 그중 86,367토큰이 캐시 입력이었습니다. <span style="background-color: #fff59d"><strong>작은 코드 변경도 하네스와 설정이 크면 입력량이 커질 수 있습니다.</strong></span>

기준일은 2026년 12월 16일입니다. macOS 26.5.1, Apple Silicon에서 npm의 `@openai/codex` 0.177.4를 썼습니다. 이 버전은 12월 12일 공개된 최신 안정판이었구요. 기존 Codex 로그인 상태를 사용했고 별도 API 키를 만들지 않았습니다.

## 무엇을 비교했나

이번 글은 Codex가 코드를 잘 짜는지 평가하는 모델 벤치마크가 아닙니다. 제가 확인한 대상은 자동 실행을 원래 작업 트리와 분리할 수 있는지, 그리고 실행 결과를 기계가 안정적으로 읽을 수 있는지 두 가지입니다.

테스트 저장소에는 파일 세 개를 넣었습니다. `calculator.py`에는 단순한 나눗셈 함수가 있었고, `test_calculator.py`에는 정상 나눗셈 테스트 하나가 있었습니다. 세 번째 파일은 최종 응답을 제한하는 JSON Schema였습니다.

Codex에는 0으로 나누는 입력을 명시적으로 검사하고, 오류 문구를 검증하는 테스트를 추가한 뒤 전체 테스트를 실행하라고 요청했습니다. 실행 옵션은 다음 세 묶음을 함께 썼습니다.

1. 변경 격리: `--worktree --sandbox workspace-write`
2. 실행 관찰: `--json`
3. 결과 계약: `--output-schema result-schema.json --output-last-message final.json`

공식 CLI 참고 문서는 `codex exec`를 비대화형 작업과 CI용 실행으로 설명합니다. `--json`은 상태 변화마다 JSONL 한 줄을 내보내구요. `--worktree`는 새 실행이나 fork 실행을 관리형 Git worktree에서 시작합니다.

## 방법 비교

| 확인 항목 | 일반 실행에서 생길 수 있는 상태 | 이번에 쓴 옵션 | 직접 확인한 결과 |
|---|---|---|---|
| 코드 변경 위치 | 현재 작업 트리 | `--worktree` | `~/.codex/worktrees/...`에만 2개 파일 수정 |
| 파일 쓰기 범위 | 설정에 따라 달라짐 | `--sandbox workspace-write` | 작업 worktree 안에서 패치 수행 |
| 진행 로그 | 사람이 읽는 터미널 출력 | `--json` | JSONL 19줄, 완료 이벤트 10건 |
| 마지막 답 | 자유 형식 문장 | `--output-schema` | 필수 필드 3개를 가진 JSON |
| 최종 답 보관 | 전체 로그에서 추출 | `--output-last-message` | 89바이트 파일로 별도 저장 |
| 테스트 결과 | 에이전트 설명에 의존 | JSONL 명령 이벤트 + 재실행 | 실패 1회 뒤 2개 통과 |

![Codex CLI worktree 격리 흐름](../media/codex-cli-worktree-automation-2026/codex-worktree-isolation.png)
*그림 1. 제가 만든 기준 저장소에서 Codex CLI 0.177.4가 관리형 worktree를 만들고 수정한 흐름입니다.*

그림처럼 원본 저장소와 작업 위치가 분리됐습니다. 실행 뒤 원본의 `calculator.py`와 테스트 파일을 확인하니 기준 커밋과 같았습니다. 원본에 남은 추적하지 않은 파일은 제가 리디렉션한 `run.jsonl`, `run.stderr`, `final.json` 세 개뿐이었습니다.

반면 관리형 worktree의 diff에는 `b == 0` 검사 두 줄과 테스트 네 줄이 있었습니다. <span style="background-color: #fff59d"><strong>코드 변경은 2개 파일, 6줄로 정확히 격리됐습니다.</strong></span> 브랜치를 어지럽히지 않고 결과부터 검토하려는 자동화에 맞는 동작이었어요.

## 실행 명령과 결과

설치는 전역 Codex를 덮어쓰지 않도록 `npx`로 버전을 고정했습니다.

~~~bash
npx -y @openai/codex@0.177.4 --version
~~~

~~~text
codex-cli 0.177.4
~~~

기준 파일을 커밋한 뒤 아래 명령을 실행했습니다. 위험한 우회 플래그는 쓰지 않았고 쓰기 가능한 범위를 `workspace-write`로 지정했습니다.

~~~bash
PROMPT='Add explicit zero-division validation to divide(), add a test that checks the error message, run all tests, and return the required JSON result.'
~~~

~~~bash
/usr/bin/time -p npx -y @openai/codex@0.177.4 exec \
  --worktree \
  --json \
  --sandbox workspace-write \
  --output-schema result-schema.json \
  --output-last-message final.json \
  "$PROMPT" \
  > run.jsonl 2> run.stderr
~~~

벽시계는 25.80초였습니다. Codex는 먼저 저장소와 함수를 읽고 테스트를 추가했습니다. 첫 실행에서는 기대한 오류 문구와 Python 기본 문구가 달라 실패했습니다. 그다음 함수에 명시적 검사를 넣고 전체 테스트와 `git diff --check`를 함께 실행했습니다.

~~~text
test_division_by_zero ... ok
test_regular_division ... ok

Ran 2 tests in 0.000s
OK
~~~

마지막 답은 설명 문단이 아니라 Schema에 맞는 JSON이었습니다.

~~~json
{"status":"fixed","tests_passed":2,"changed_files":["calculator.py","test_calculator.py"]}
~~~

JSONL에서는 `command_execution` 완료가 4건, `file_change` 완료가 2건, 에이전트 메시지가 2건이었습니다. 설정 경고도 `error` 이벤트 2건으로 보였습니다. 최종 `turn.completed`에는 토큰 집계가 붙었습니다.

![Codex CLI 실행 이벤트와 토큰 사용량](../media/codex-cli-worktree-automation-2026/codex-run-events-and-tokens.png)
*그림 2. `run.jsonl`과 `/usr/bin/time` 출력에서 제가 다시 집계한 단일 실행 측정값입니다.*

입력은 108,660토큰, 출력은 377토큰이었습니다. 캐시 입력은 86,367토큰으로 입력의 79.5%였고, 비캐시 입력은 22,293토큰이었습니다. 코드 여섯 줄을 고친 결과만 보면 입력이 커 보이죠. 이 수치에는 사용자 설정, 지침, 도구 설명처럼 에이전트 실행 환경이 함께 들어갑니다.

<span style="background-color: #fff59d"><strong>JSONL은 결과 JSON과 역할이 달랐습니다.</strong></span> `final.json`은 다음 자동화 단계가 읽을 결론이고, `run.jsonl`은 어떤 명령과 패치가 있었는지 감사할 기록입니다. 둘 중 하나만 남기면 성공 여부나 실행 과정을 다시 확인하기 어렵습니다.

## 언제 무엇을 쓰나

기존 변경이 있는 저장소에서 에이전트 제안을 먼저 볼 때 `--worktree`가 적합했습니다. 원본 작업 트리를 건드리지 않으므로 diff를 별도 위치에서 검토할 수 있습니다. 다만 결과가 자동으로 원본 브랜치에 합쳐지는 것은 아닙니다. 채택 절차는 따로 정해야 합니다.

CI나 배치 실행의 진행 상태를 수집할 때 `--json`을 쓰면 됩니다. 한 줄에 이벤트 하나라 스트리밍 파서가 읽기 쉽습니다. 이번에는 실패 테스트의 명령, 종료 코드 1, 수정 뒤 종료 코드 0을 각각 확인할 수 있었습니다.

**다음 프로그램이 결과를 바로 소비할 때** `--output-schema`와 `--output-last-message`를 같이 쓰는 편이 낫습니다. 예를 들어 `status`가 `fixed`일 때만 검토 단계를 시작하고, `changed_files`를 정책 검사에 넘길 수 있습니다. 자유 형식 한국어 문장에서 파일명을 다시 뽑을 필요가 없어요.

**대화 기록을 이어야 할 때**는 제약을 먼저 봐야 합니다. 공식 문서상 `--worktree`는 `resume`, `review`, `--ephemeral`, `--ignore-user-config`와 함께 쓸 수 없습니다. 새 실행이나 fork 경로로 설계해야 합니다.

**사람이 직접 확인할 수 없는 무인 실행**이라면 샌드박스와 시간 제한을 함께 두세요. 이번에는 `workspace-write`를 썼고 명령 전체에 10분 제한을 뒀습니다. `--dangerously-bypass-approvals-and-sandbox`는 쓰지 않았습니다.

## 제가 직접 확인한 것

제가 직접 만든 저장소를 기준 커밋으로 고정한 다음 Codex CLI 0.177.4를 한 번 실행했습니다. npm 최신 버전과 GitHub 최신 릴리스가 모두 0.177.4인지도 따로 확인했습니다. 공식 저장소는 Apache-2.0 라이선스였습니다.

실행이 끝난 뒤에는 원본과 관리형 worktree를 각각 열었습니다. 원본 코드가 그대로인지, worktree diff가 2개 파일과 6줄인지 확인했구요. 관리형 worktree에서 `python3 -m unittest -v`도 다시 실행해 테스트 2개가 통과하는 것을 봤습니다.

JSONL 19줄은 Python으로 다시 읽어 이벤트 유형을 셌습니다. 토큰 수는 `turn.completed`의 `usage` 필드에서 가져왔습니다. 그림 1은 실제 worktree 위치와 diff를 바탕으로 그렸고, 그림 2는 이벤트 건수와 토큰 집계를 옮긴 것입니다.

실행 중 경고도 숨기지 않았습니다. 기존 사용자 설정의 `multi_agent` 키가 deprecated라는 이벤트가 두 번 나왔고, 한 MCP 서버는 시작이 늦어 이번 턴에서 빠졌습니다. 그래도 코드 수정과 테스트는 끝났습니다. <span style="background-color: #fff59d"><strong>종료 코드 0만 보면 놓치는 경고가 JSONL에는 남아 있었습니다.</strong></span>

의외였던 부분은 테스트를 한 번 실패시킨 과정이 오히려 관찰하기 좋았다는 점입니다. 최종 답만 보면 한 번에 성공한 것처럼 보이지만, 이벤트 로그에는 실패와 수정이 구분됩니다. 자동화에서는 마지막 상태와 중간 오류를 따로 집계해야겠더라구요.

## 한계와 반론

- **과제가 작습니다.** 함수 하나와 테스트 하나를 고친 결과라 대규모 저장소의 worktree 생성 시간, 빌드 캐시, 서브모듈 동작은 확인하지 못했습니다.
- **한 번 실행했습니다.** 25.80초와 토큰 수는 이 과제의 단일 측정값입니다. 모델 부하와 캐시 상태에 따른 분산을 말할 자료는 아닙니다.
- **모델 품질 비교가 아닙니다.** 다른 코딩 에이전트나 Codex 버전과 같은 과제를 반복하지 않았습니다. 이번 결론은 CLI의 격리와 출력 계약에 한정됩니다.
- **기존 사용자 설정을 읽었습니다.** 그래서 deprecated 설정과 MCP 시작 지연이 로그에 포함됐습니다. 깨끗한 CI 설정에서는 이벤트 수와 입력 토큰이 달라질 수 있습니다.
- **worktree 결과를 합치지 않았습니다.** 생성과 격리는 확인했지만, 여러 에이전트 결과를 자동 병합하거나 충돌을 해결하는 단계는 이번 범위 밖입니다.
- **비용을 환산하지 않았습니다.** 캐시 입력과 비캐시 입력을 구분했지만 구독 또는 API 요금으로 바꾸지 않았습니다.
- **보안 경계를 공격해 보지 않았습니다.** `workspace-write`에서 정상 과제만 실행했습니다. 탈출 시도나 악성 저장소 지침에 대한 평가가 아닙니다.

## 적용 규칙

1. 자동 실행은 버전을 고정하세요. 이번에는 `npx -y @openai/codex@0.177.4`로 전역 설치와 분리했습니다.
2. 기준 커밋을 만든 뒤 `--worktree`를 쓰세요. 추적하지 않은 입력만 있는 상태에서는 재현과 diff 비교가 어려워집니다.
3. 무인 실행에는 `--sandbox workspace-write`와 외부 시간 제한을 함께 두세요. 위험한 우회 플래그는 사용하지 마세요.
4. `--json` 전체 로그와 `--output-last-message`의 최종 답을 둘 다 보관하세요. <span style="background-color: #fff59d"><strong>하나는 감사 기록이고 하나는 다음 단계의 입력입니다.</strong></span>
5. 최종 답은 `--output-schema`로 제한하고, enum과 필수 필드를 작게 잡으세요. 이번에는 상태 두 값과 파일 목록만 허용했습니다.
6. 종료 코드 0이어도 JSONL의 `error` 이벤트를 세세요. 이번 실행에는 설정 경고 2건과 MCP 시작 지연이 있었습니다.
7. 결과를 채택하기 전에 관리형 worktree에서 테스트를 다시 실행하고 `git diff --check`와 변경 파일 목록을 확인하세요.
8. 입력 토큰을 과제 코드 크기로만 설명하지 마세요. 이번 작은 수정도 실행 환경을 포함해 108,660토큰을 썼습니다.

## 자주 묻는 질문

**`--worktree`를 쓰면 원본 브랜치에 자동 반영되나요?** 이번 실행에서는 반영되지 않았습니다. 변경은 detached 상태의 관리형 worktree에 남았습니다. diff를 검토한 뒤 별도 채택 절차가 필요합니다.

**JSON Schema를 쓰면 명령 실행도 제한되나요?** 아닙니다. Schema는 마지막 모델 응답의 모양을 제한합니다. 명령과 파일 쓰기 범위는 샌드박스, 권한, 작업 지침으로 따로 통제해야 합니다.

**`--json`만 저장하면 충분한가요?** 감사에는 유용합니다. 다만 다음 단계가 최종 결론을 찾으려면 이벤트를 순회해야 합니다. 이번처럼 마지막 답도 별도 파일로 저장하면 파서가 단순해집니다.

**작은 수정인데 왜 입력 토큰이 많나요?** 코드 외에도 에이전트 지침, 도구 정의, 사용자 설정이 입력에 포함됩니다. 이번 수치는 79.5%가 캐시 입력이었지만 절대 입력량 자체는 108,660토큰이었습니다.

## 참고 자료

1. [OpenAI Codex CLI 공식 안내](https://developers.openai.com/codex/cli)
2. [Codex CLI 명령 참고 문서](https://developers.openai.com/codex/cli/reference.md#codex-exec)
3. [Codex CLI 0.177.4 공식 릴리스](https://github.com/openai/codex/releases/tag/rust-v0.177.4)
4. [OpenAI Codex 공식 저장소](https://github.com/openai/codex)
5. [Codex Apache-2.0 라이선스](https://github.com/openai/codex/blob/main/LICENSE)

이 글은 제가 여러 자료를 비교·정리하고 일부는 에이전트를 활용해 실행하고 확인한 내용으로 발행하였습니다.
