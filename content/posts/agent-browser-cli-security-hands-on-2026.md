---
title: "AI 에이전트 브라우저 자동화: agent-browser 0.45.1 실행·보안 설정 실측"
date: 2026-12-23
author: 한준구(코난쌤)
description: "agent-browser 0.45.1로 로컬 업무 폼을 조작하고 스냅샷, 배치 실행, 접근성 검사, 도메인 허용 목록과 액션 정책을 직접 검증했습니다."
tags: [AI 에이전트, 브라우저 자동화, agent-browser, CLI, 보안]
draft: true
refactor_hub: web-gui-agents-02
refactor_status: queued
---

## 한눈에 보는 결론

- agent-browser 0.45.1은 입력창과 버튼에 `@e2`, `@e4` 같은 참조를 붙였습니다. <span style="background-color: #fff59d"><strong>좌표 계산 없이 폼 입력부터 결과 확인까지 끝냈습니다.</strong></span>
- 6단계 작업을 명령 6번으로 실행하면 8.63초, `batch`로 묶으면 3.52초였습니다. <span style="background-color: #fff59d"><strong>이번 측정에서 배치 실행이 5.11초 짧았습니다.</strong></span>
- 보안 기능은 기본으로 켜지지 않습니다. `--allowed-domains`, `--action-policy`, `--content-boundaries`를 제가 직접 넣어야 했습니다.
- 허용하지 않은 `example.com` 이동과 정책에서 막은 `eval`은 모두 종료 코드 1로 실패했습니다. <span style="background-color: #fff59d"><strong>실패 뒤 현재 주소는 로컬 페이지에 그대로 남았습니다.</strong></span>
- 이 도구는 브라우저 조작 CLI입니다. 자연어 `chat`에는 별도 AI Gateway 키가 필요해서 이번 실습에서는 모델 호출 없이 명령만 확인했습니다.

기준일은 2026년 12월 23일입니다. macOS 26.5.1 arm64, Node.js 24.11.1, npm 11.6.2에서 npm 패키지 버전을 0.45.1로 고정했습니다.

## 무엇을 확인했나

agent-browser는 AI 에이전트가 셸 명령으로 브라우저를 조작하도록 만든 Rust CLI입니다. 공식 README에 따르면 첫 명령이 백그라운드 데몬을 시작하고, 같은 세션의 다음 명령이 열린 브라우저를 이어서 씁니다.

이번에는 제가 만든 로컬 업무 요청 페이지를 대상으로 다섯 가지를 확인했습니다.

1. `snapshot -i`가 입력창, 선택 상자, 버튼을 참조와 함께 찾는지 봤습니다.
2. `fill`, `select`, `click`, `wait`, `get text`로 폼 한 건을 저장했습니다.
3. 명령을 따로 부르는 방식과 `batch` 한 번으로 묶는 방식의 벽시계 시간을 한 번씩 쟀습니다.
4. `a11y`로 WCAG 2 A·AA 규칙을 검사했습니다.
5. 도메인 허용 목록, 액션 정책, 콘텐츠 경계가 실제 출력과 종료 코드에 반영되는지 확인했습니다.

페이지는 외부 서비스를 복사하지 않고 직접 만들었습니다. 제목 입력, 우선순위 선택, 요청 추가, 전체 삭제 버튼이 있구요. 요청을 추가하면 450ms 뒤 상태 문구가 `저장 완료 · 1건`으로 바뀝니다.

## 방법 비교

| 확인 방법 | 입력 | 이번 실행 결과 | 쓰기 좋은 지점 |
|---|---|---|---|
| `snapshot -i` | 현재 페이지 | 상호작용 요소 4개와 제목 2개에 참조 부여 | 에이전트가 다음 동작 대상을 고를 때 |
| 개별 명령 | open부터 get text까지 6회 호출 | 8.63초, 최종 상태 1건 | 중간 출력을 읽고 다음 행동을 바꿀 때 |
| `batch --bail` | 같은 흐름을 한 번에 전달 | 3.52초, 최종 상태 1건 | 절차와 선택자가 이미 확정됐을 때 |
| `a11y` | WCAG 2 A·AA 태그 | 위반 0, 통과 14, 불완전 0 | 자체 페이지의 접근성 회귀를 볼 때 |
| 정책 검사 | 외부 이동과 `eval` 실행 | 둘 다 종료 코드 1 | 자동화 범위를 실행 전에 제한할 때 |

8.63초와 3.52초는 각각 한 번 측정한 값입니다. 브라우저 시작, `npx` 실행, 로컬 기기 상태가 섞여 있으므로 일반적인 성능 수치로 확대하면 안 됩니다.

## 설치와 실행 환경

먼저 npm 메타데이터에서 최신 버전, 저장소, 라이선스를 확인했습니다.

```bash
npm view agent-browser version license repository.url --json
npx -y agent-browser@0.45.1 --version
```

확인된 버전은 0.45.1이고 라이선스는 Apache-2.0이었습니다. 공식 저장소의 같은 버전 변경 기록에는 액션 정책 적용 범위 보강, 동시 세션 제한, 동작 뒤 변화만 돌려주는 `--observe` 등이 적혀 있습니다.

브라우저는 다음 명령으로 설치했습니다.

```bash
npx -y agent-browser@0.45.1 install
```

Chrome for Testing 159.0.8154.112의 192MB 압축 파일을 내려받았고 설치 명령은 23.65초 걸렸습니다. 설치 위치는 사용자 홈 아래 agent-browser 전용 브라우저 폴더였습니다.

`doctor --offline --quick --json`도 먼저 돌렸습니다. 환경·브라우저·녹화 도구·데몬 점검에서 실패 0, 통과 8이 나왔습니다.

## 스냅샷과 폼 실행 결과

실행 세션에는 `workflow`라는 이름을 붙였습니다. 탐색 범위는 로컬 호스트 하나로 제한했고, `eval`, 다운로드, 업로드를 거부하는 정책 파일도 함께 적용했습니다.

```bash
npx -y agent-browser@0.45.1 \
  --session workflow \
  --allowed-domains 127.0.0.1 \
  --action-policy ./policy.json \
  --content-boundaries \
  open http://127.0.0.1:8765

npx -y agent-browser@0.45.1 --session workflow snapshot -i
```

스냅샷에는 제목 입력창 `@e2`, 우선순위 선택 상자 `@e3`, 요청 추가 버튼 `@e4`, 전체 삭제 버튼 `@e5`가 나왔습니다. DOM 전체를 덤프하지 않고 이번 작업에 필요한 요소를 짧은 텍스트로 확인할 수 있었습니다.

`--content-boundaries`를 켠 출력은 임의의 nonce와 현재 origin을 시작·종료 표식에 넣었습니다. 페이지에서 읽은 문구와 CLI 자체 메시지를 오케스트레이터가 구분할 수 있도록 돕는 구조입니다.

![agent-browser 스냅샷 참조가 표시된 로컬 업무 요청 페이지](../media/agent-browser-cli-security-hands-on-2026/first-screen.png)
*그림 1. 제가 만든 로컬 페이지를 연 뒤 `screenshot --annotate`로 참조 위치를 표시했습니다.*

다음 명령으로 제목을 채우고 높은 우선순위를 골랐습니다.

```bash
agent-browser --session workflow fill @e2 "12월 보고서 검토"
agent-browser --session workflow select @e3 high

agent-browser --session workflow click @e4
agent-browser --session workflow wait --text "저장 완료 · 1건"
agent-browser --session workflow get text "#status"
agent-browser --session workflow get text "#queue"
```

상태 출력은 `저장 완료 · 1건`, 목록 출력은 `12월 보고서 검토 · high`였습니다. 450ms 지연이 끝나기 전에 고정 시간을 추측하지 않고, 실제 문구가 나타날 때까지 `wait --text`로 기다렸습니다.

<span style="background-color: #fff59d"><strong>상태 확인 명령을 작업 성공 조건에 넣은 점이 핵심입니다.</strong></span> 클릭 성공 메시지만 보고 끝내면 페이지 내부 저장 결과까지 확인한 것은 아닙니다.

![agent-browser로 폼 입력을 끝낸 뒤의 상태](../media/agent-browser-cli-security-hands-on-2026/completed-state.png)
*그림 2. 제목 입력, 우선순위 선택, 요청 추가 뒤 상태와 목록을 같은 세션에서 확인했습니다.*

## 개별 명령과 배치 실행 결과

같은 작업을 새 세션 두 개에서 다시 실행했습니다. 첫 세션은 `open`, `fill`, `select`, `click`, `wait`, `get text`를 셸 명령 6번으로 나눴습니다.

두 번째 세션은 다음처럼 한 번의 `batch --bail` 호출로 묶었습니다.

```bash
agent-browser --session batchflow \
  --allowed-domains 127.0.0.1 \
  --action-policy ./policy.json \

  batch --bail \
  'open http://127.0.0.1:8765' \
  'fill #title "배치 실행 확인"' \
  'select #priority high' \

  'click button[type=submit]' \
  'wait --text "저장 완료 · 1건"' \
  'get text #status'
```

두 방식 모두 상태 문구가 1건으로 끝났습니다. 벽시계 시간은 개별 호출 8.63초, 배치 3.52초였습니다. 차이는 5.11초였구요.

이번 수치를 일반화할 수 없습니다. 한 번씩만 실행했고 `npx` 프로세스 시작 비용도 포함됐습니다.

그래도 <span style="background-color: #fff59d"><strong>중간 판단이 필요 없는 확정 절차를 한 호출로 묶을 이유</strong></span>는 확인했습니다.

`--bail`을 붙였기 때문에 앞 단계가 실패하면 뒤 명령을 계속 실행하지 않습니다. 결제나 삭제 같은 작업에서는 배치 속도보다 실패 뒤 중단 조건을 먼저 검토해야 합니다.

## 보안 설정 결과

공식 보안 문서는 탐색, 액션, 출력 제어가 선택 사항이며 기본 상태에서는 제한이 없다고 설명합니다. 설치만 하고 바로 에이전트에 넘기면 도메인 허용 목록과 액션 거부 정책이 자동으로 생기지 않습니다.

제가 쓴 정책 파일은 다음과 같습니다.

```json
{
  "default": "allow",
  "deny": ["eval", "download", "upload"]
}
```

같은 세션에서 `eval 'document.title'`을 실행하자 정책이 `evaluate` 액션을 거부했다는 오류와 함께 종료 코드 1이 나왔습니다.

이어서 `open https://example.com`을 실행하자 허용 목록에 없는 도메인이라는 오류와 종료 코드 1이 나왔습니다. 그 뒤 `get url`의 결과는 여전히 `http://127.0.0.1:8765/`였습니다.

<span style="background-color: #fff59d"><strong>허용 목록은 외부 탐색을 실제로 막았고 기존 페이지 상태도 유지했습니다.</strong></span>

공식 문서상 하위 리소스, WebSocket, EventSource, `sendBeacon`도 제어 대상입니다. 이 네 경로는 재현하지 못했습니다.

## 접근성 검사 결과

현재 세션에서 다음 명령을 실행했습니다.

```bash
agent-browser --session workflow a11y \
  --tags wcag2a,wcag2aa --json
```

내장된 axe-core 4.12.1이 동작했고 위반 0, 불완전 판정 0, 통과 14, 해당 없음 46을 반환했습니다. <span style="background-color: #fff59d"><strong>이 숫자는 제가 만든 한 페이지의 현재 상태만 설명합니다.</strong></span>

위반 0만으로 사이트 전체 접근성을 인증할 수 없습니다. 키보드 이동 순서와 실제 사용자 과업은 이번 자동 검사에 넣지 않았습니다.

그래도 폼 자동화와 접근성 검사를 같은 세션에서 이어 실행할 수 있었습니다. 에이전트가 기능 검증 뒤 `a11y --json` 결과를 CI 산출물로 남기는 흐름에는 바로 붙일 수 있습니다.

## 언제 무엇을 쓰나

대상이 아직 낯선 페이지라면 먼저 `snapshot -i`를 쓰는 편이 좋습니다. 참조와 접근 가능한 이름을 읽은 뒤 한 단계씩 동작하고 결과를 다시 확인하면 됩니다.

선택자와 성공 조건이 이미 고정된 회귀 테스트라면 `batch --bail`이 맞습니다. 이번 실행처럼 프로세스 호출 수를 줄일 수 있구요. 실패 단계 뒤의 명령도 멈출 수 있습니다.

외부 사이트를 다루면 세션 시작 명령에 `--allowed-domains`를 넣으세요. CDN이나 API 도메인이 빠지면 페이지가 깨질 수 있으므로 실제 네트워크 구성을 보고 필요한 도메인만 추가해야 합니다.

페이지 안의 텍스트를 모델 입력으로 넘기면 `--content-boundaries`를 함께 쓰는 편이 좋습니다. 이 표식 하나가 프롬프트 주입을 제거해 주는 것은 아니며, 오케스트레이터가 경계를 존중해야 합니다.

스크립트 평가가 필요하지 않은 작업은 액션 정책에서 `eval`을 막아 두세요. 공식 문서도 허용 목록 보호를 강화하려면 `eval` 거부를 권합니다.

## 제가 직접 확인한 것

제가 직접 만든 HTML 페이지를 로컬 서버로 띄우고 agent-browser 0.45.1을 설치해 실행했습니다. Chrome for Testing 설치 크기와 시간, 스냅샷 참조, 폼 입력 결과, 접근성 JSON을 실제 출력으로 확인했습니다.

개별 명령과 배치 실행은 각각 별도 세션에서 같은 입력과 성공 문구를 사용했습니다. 두 실행 모두 최종 상태가 1건인지 확인한 뒤 벽시계 시간을 기록했습니다.

보안 설정은 문서만 읽고 적지 않았습니다. 허용하지 않은 외부 주소와 정책에서 막은 `eval`을 실제로 요청했고, 종료 코드 1과 현재 URL을 확인했습니다.

공식 저장소도 별도 샌드박스에 내려받아 README, 보안 문서, 0.45.1 변경 기록과 Apache-2.0 라이선스를 봤습니다. 자연어 `chat`, 클라우드 브라우저, 로그인 보관함, Firefox와 Safari 엔진은 실행하지 못했습니다.

## 한계와 반론

- **작은 로컬 페이지 하나입니다.** iframe, shadow DOM, 로그인, 파일 업로드가 있는 실제 서비스의 성공률을 설명하지 못합니다.
- **성능 측정이 한 번뿐입니다.** 8.63초와 3.52초에는 캐시와 프로세스 시작 비용이 섞였습니다.
- **보안 경계를 전부 공격하지 않았습니다.** 외부 최상위 탐색과 `eval` 거부만 실행했습니다. 하위 리소스와 WebRTC 경로는 공식 문서 범위로 남겼습니다.
- **Chrome만 썼습니다.** 0.45.1이 지원하는 Firefox, Safari, iOS, 클라우드 공급자 동작은 확인하지 않았습니다.
- **모델의 도구 선택은 평가하지 않았습니다.** 이번 결과는 사람이 정한 CLI 절차의 실행 기록입니다. 에이전트가 올바른 참조와 명령을 고르는 정확도는 별도 평가가 필요합니다.
- **접근성 자동 검사만 했습니다.** axe-core 위반 0으로 실제 사용자 검증을 대신할 수 없습니다.

## 적용 규칙

1. 버전을 `agent-browser@0.45.1`처럼 고정하고 `doctor` 결과를 먼저 남기세요.
2. 새 페이지에서는 `snapshot -i`로 대상을 찾고, DOM이 크게 바뀌면 새 스냅샷을 받으세요.
3. 클릭 뒤에는 성공 문구나 URL을 `wait`와 `get`으로 다시 확인하세요.
4. 중간 판단이 없는 절차만 `batch --bail`로 묶으세요.
5. 세션 시작 때 필요한 도메인을 허용 목록으로 제한하고, 필요 없는 `eval`, 업로드, 다운로드를 정책에서 막으세요.
6. 페이지 출력이 모델로 들어가면 콘텐츠 경계를 켜고 origin을 기록하세요.
7. 기능 테스트 뒤 `a11y --json`을 실행하되, 자동 검사 통과를 사용자 검증으로 확대하지 마세요.
8. 로그인이나 결제처럼 위험한 작업은 별도 프로필과 확인 정책을 설계한 뒤 붙이세요.

## 자주 묻는 질문

**agent-browser는 AI 모델 없이도 실행되나요?** 네. 이번 실습의 `open`, `snapshot`, `fill`, `click`, `wait`, `a11y`는 모델 API 없이 실행했습니다. 자연어 `chat`에는 별도 AI Gateway 키가 필요합니다.

**Playwright 스크립트 대신 쓸 수 있나요?** 한 단계씩 상태를 읽고 행동하는 에이전트 작업에는 CLI가 편했습니다. 고정된 대규모 회귀 테스트의 유지보수성과 병렬 실행은 이번 글에서 비교하지 않았습니다.

**스냅샷 참조는 계속 유지되나요?** 공식 README는 탐색이나 DOM 변경 뒤 새 스냅샷을 받으라고 안내합니다. 이번에도 첫 화면에서 참조를 얻은 뒤 작업했고, 다음 작업은 CSS 선택자와 상태 문구로 검증했습니다.

**도메인 허용 목록만 넣으면 안전한가요?** 공식 문서는 운영체제 방화벽과 기능 범위가 다르다고 명시합니다. 액션 정책, 콘텐츠 경계, 확인 절차와 하위 네트워크 통제를 작업 위험에 맞게 함께 써야 합니다.

## 참고 자료

1. [agent-browser 공식 저장소](https://github.com/vercel-labs/agent-browser)
2. [agent-browser 공식 보안 문서](https://agent-browser.dev/security)
3. [agent-browser 공식 명령 문서](https://agent-browser.dev/commands)
4. [agent-browser 0.45.1 변경 기록](https://agent-browser.dev/changelog)
5. [agent-browser npm 패키지](https://www.npmjs.com/package/agent-browser/v/0.45.1)

이 글은 제가 여러 자료를 비교·정리하고 일부는 에이전트를 활용해 실행하고 확인한 내용으로 발행하였습니다.
