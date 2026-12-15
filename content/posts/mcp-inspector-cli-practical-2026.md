---
title: "MCP 서버 디버깅 실전: MCP Inspector CLI로 목록·호출·오류 코드 검증"
date: 2026-12-12
author: 한준구(코난쌤)
description: "MCP Inspector 2.19.0 CLI를 로컬 테스트 서버에 연결해 도구 목록, 정상 호출, 입력 오류, isError, App 메타데이터와 종료 코드를 직접 확인했습니다."
tags: [MCP, MCP Inspector, AI 에이전트, 개발 도구, 디버깅]
draft: true
refactor_hub: dev-tools-01
refactor_status: queued
---

## 한눈에 보는 결론

- MCP 서버를 에이전트에 붙이기 전에 <span style="background-color: #fff59d"><strong>`tools/list`와 `tools/call`을 CLI에서 먼저 확인하면 됩니다.</strong></span> 모델 응답과 서버 오류를 한꺼번에 보지 않아도 돼서 원인 범위가 줄어들죠.
- `--format json`을 붙이니 정상 호출 결과를 바로 파싱할 수 있었습니다. 제가 만든 계산 도구는 <span style="background-color: #fff59d"><strong>37,500원에서 12%를 뺀 33,000원</strong></span>을 반환했습니다.
- 잘못된 입력과 서버가 반환한 `isError:true`는 모두 <span style="background-color: #fff59d"><strong>종료 코드 5</strong></span>로 끝났습니다. CI에서 성공처럼 다음 단계로 넘어가는 일을 막기 좋구요.
- 설치 전에 Node 버전을 봐야 합니다. 2.19.0 패키지는 `^22.23.4 || ^24.22.1 || >=26.12.1`을 요구했고, 제 Node 24.11.1에서는 경고가 떴습니다.
- 이번 확인 범위는 로컬 stdio와 CLI입니다. Web UI, TUI, 원격 HTTP, OAuth는 실행하지 않았습니다.

## 무엇을 비교했나

MCP 서버가 이상할 때 확인할 대상을 네 단계로 나눴습니다.

1. **발견:** 서버가 내놓는 도구 이름, 설명, 입력 스키마를 `tools/list`로 봤습니다.
2. **정상 호출:** 숫자 세 개를 받는 `cart_total`을 호출해 결과 JSON을 확인했습니다.
3. **실패 호출:** 스키마를 어긴 입력과 서버가 의도적으로 `isError:true`를 돌려주는 경우를 나눠 봤습니다.
4. **App 메타데이터:** 도구를 실행하지 않고 `--app-info`로 UI 리소스 유무를 확인했습니다.

공식 문서에서 Inspector는 Web, CLI, TUI 세 클라이언트와 실험 단계인 `mcpdo`를 한 패키지로 제공합니다. 이번에는 자동화에 넣기 쉬운 CLI만 골랐습니다. 화면을 보는 점검보다 재실행 가능한 명령과 종료 코드가 필요했기 때문입니다.

## 방법 비교

| 확인 방법 | 제가 실행한 것 | 확인되는 문제 | 이번 결과 |
|---|---|---|---|
| `tools/list` | 도구 목록을 JSON으로 출력 | 이름·설명·입력 스키마 누락 | 2개 도구와 JSON Schema 확인 |
| 정상 `tools/call` | 가격·수량·할인율 전달 | 인수 전달·결과 직렬화 오류 | 합계 33,000, 종료 코드 0 |
| 입력 오류 | `quantity=0` 전달 | 스키마 검증이 실제로 작동하는지 | 오류 본문 출력, 종료 코드 5 |
| 도구 오류 | 없는 SKU 조회 | `isError:true` 처리 | 오류 본문 출력, 종료 코드 5 |
| `--app-info` | 계산 도구의 UI 정보 조회 | MCP App 리소스 유무 | `hasApp:false`, 종료 코드 2 |

![MCP Inspector CLI 검증 흐름](../media/mcp-inspector-cli-practical-2026/inspector-flow.png)

## 실행 환경과 테스트 설계

기준일은 2026년 12월 12일입니다. npm의 `latest`는 `@modelcontextprotocol/inspector` 2.19.0이었고, 테스트 서버에는 `@modelcontextprotocol/sdk` 1.32.2와 Zod 3을 썼습니다.

환경은 macOS, Node 24.11.1, npm 11.6.2입니다. 서버와 내려받은 패키지는 블로그 저장소 밖의 샌드박스에 뒀습니다. 외부 API와 자격 증명은 쓰지 않았습니다.

테스트 서버에는 도구를 두 개 등록했습니다. `cart_total`은 가격, 수량, 할인율을 받아 합계를 계산합니다. `quantity`는 양의 정수이고 할인율은 0~1이어야 합니다.

`inventory_lookup`은 일부러 `isError:true`를 반환합니다. 입력 검증에서 막힌 실패와 도구 내부에서 반환한 실패가 CLI에서 어떻게 보이는지 구분하기 위한 장치입니다.

Inspector 버전과 패키지의 Node 요구 조건은 다음 명령으로 확인했습니다.

```bash
npm view @modelcontextprotocol/inspector version
npm view @modelcontextprotocol/inspector@2.19.0 engines --json
```

출력은 다음과 같았습니다.

```text
2.19.0
{
  "node": "^22.23.4 || ^24.22.1 || >=26.12.1"
}
```

제 Node는 24.11.1이라 지원 범위보다 낮았습니다. 실제 CLI 명령은 끝까지 실행됐지만, 첫 실행 때 `EBADENGINE` 경고가 나왔습니다. <span style="background-color: #fff59d"><strong>실행됐다는 사실과 지원되는 조합이라는 판단은 구분해야 합니다.</strong></span>

## 실행 결과

먼저 서버가 공개한 도구와 스키마를 조회했습니다.

```bash
npx --yes @modelcontextprotocol/inspector@2.19.0 \
  --cli node server.mjs \
  --method tools/list --format json
```

출력에는 `cart_total`, `inventory_lookup` 두 도구가 들어 있었습니다. `cart_total.quantity`에는 `integer`와 `exclusiveMinimum: 0`, 할인율에는 `minimum: 0`, `maximum: 1`이 표시됐습니다.

목록만 보고 끝내면 서버 프로세스가 뜬다는 사실만 확인한 셈입니다. 실제 인수 전달과 결과 직렬화까지 보려고 정상 호출을 이어서 실행했습니다.

```bash
npx --yes @modelcontextprotocol/inspector@2.19.0 \
  --cli node server.mjs \
  --method tools/call --tool-name cart_total \
  --tool-arg price=12500 --tool-arg quantity=3 \
  --tool-arg discount=0.12 --format json
```

```json
{"result":{"content":[{"type":"text","text":"{\"subtotal\":37500,\"discount\":0.12,\"total\":33000}"}]}}
```

정상 호출은 종료 코드 0이었습니다. `--format json`이 결과를 하나의 봉투로 감싸므로 `jq .result` 같은 후속 검사를 붙이기 쉬운 형태였어요.

다음은 수량을 0으로 바꿨습니다.

```bash
npx --yes @modelcontextprotocol/inspector@2.19.0 \
  --cli node server.mjs \
  --method tools/call --tool-name cart_total \
  --tool-arg price=12500 --tool-arg quantity=0 --format json
```

```text
Input validation error: Number must be greater than 0 at quantity
{"error":{"code":"tool_is_error", ...}}
exit 5
```

SDK의 입력 검증 오류가 MCP 오류 본문으로 출력됐고, Inspector는 이를 성공으로 처리하지 않았습니다. <span style="background-color: #fff59d"><strong>본문의 `isError`만 읽지 않아도 셸 종료 코드로 실패를 잡을 수 있었습니다.</strong></span>

도구가 직접 오류를 반환하는 경우도 확인했습니다.

```bash
npx --yes @modelcontextprotocol/inspector@2.19.0 \
  --cli node server.mjs \
  --method tools/call --tool-name inventory_lookup \
  --tool-arg sku=NO-SUCH-SKU --format json
```

```text
unknown sku: NO-SUCH-SKU
tool_is_error
exit 5
```

입력 검증 실패와 도구 내부 실패 모두 종료 코드 5였습니다. 둘을 더 세밀하게 나누려면 출력의 오류 본문이나 JSON을 함께 보관해야 합니다.

![MCP Inspector CLI 실제 실행 결과](../media/mcp-inspector-cli-practical-2026/inspector-output.png)

도구를 부르지 않고 MCP App UI 메타데이터도 조회했습니다.

```bash
npx --yes @modelcontextprotocol/inspector@2.19.0 \
  --cli node server.mjs \
  --method tools/call --tool-name cart_total --app-info
```

```text
{"hasApp":false,"toolName":"cart_total"}
{"error":{"code":"no_app", ...}}
exit 2
```

공식 CLI 문서가 설명한 대로 App이 없는 도구는 코드 2로 끝났습니다. <span style="background-color: #fff59d"><strong>도구 실패 코드 5와 App 없음 코드 2가 분리됐습니다.</strong></span> CI에서는 둘을 같은 실패로 묶지 않아야 하죠.

## 언제 무엇을 쓰나

**개발 중 빠른 점검에는 CLI가 맞습니다.** 도구 목록 한 번, 대표 정상 호출 한 번, 의도한 실패 한 번을 명령으로 남길 수 있습니다. 서버를 고친 뒤 그대로 다시 돌리면 됩니다.

**스키마를 눈으로 탐색하거나 OAuth 흐름을 볼 때는 Web UI가 낫습니다.** 공식 문서는 Web UI를 기본이자 가장 풍부한 화면으로 설명합니다. 이번 글에서는 실행하지 않았습니다.

**브라우저를 열기 어렵고 대화형 탐색이 필요하면 TUI를 고를 수 있습니다.** CLI처럼 한 번 실행하고 끝내는 점검과 달리, 항목을 오가며 보는 용도입니다. 이 판단은 공식 기능 설명을 바탕으로 한 선택 기준이며 이번 실행 결과 비교는 아닙니다.

**CI에는 CLI와 `--format json`을 쓰면 됩니다.** 정상 결과는 종료 코드 0, 제가 만든 두 실패는 코드 5였습니다. App이 없는 상태는 코드 2였으므로 허용 여부를 작업 목적에 맞게 따로 정해야 합니다.

## 제가 직접 확인한 것

제가 직접 해 봤습니다. SDK로 작은 stdio 서버를 만들고 Inspector CLI 네 경로를 실행했습니다. 도구 목록, 정상 계산, 입력 검증 실패, 서버의 `isError:true`, App 메타데이터 조회까지 확인했어요.

정상 계산은 제가 손으로 다시 계산한 33,000원과 같았습니다. 잘못된 수량은 Zod 스키마에서 막혔고, 없는 SKU는 서버 코드가 의도한 오류 문자열을 돌려줬습니다.

처음 실행에서 예상 밖이었던 부분은 Node 엔진 경고였습니다. 최신 패키지 2.19.0의 요구 조건은 제 Node 24.11.1보다 높았습니다. 그래도 이번 네 명령은 실행됐습니다. 그래서 <span style="background-color: #fff59d"><strong>재현 환경에는 Node 버전과 경고를 함께 기록했습니다.</strong></span>

Web UI와 TUI는 열지 않았습니다. 원격 서버, SSE·HTTP 전송, OAuth 로그인, 비밀 저장소도 확인하지 못했습니다. 특히 공식 문서는 OS 키체인이 없는 환경에서 비밀이 별도 파일에 저장될 수 있다고 경고하므로, 자격 증명을 넣는 실습은 이번 범위에서 뺐습니다.

## 한계와 반론

- **테스트 서버가 작습니다.** 도구 두 개뿐이고 리소스, 프롬프트, 샘플링, 장시간 작업은 없습니다. 복잡한 서버에서 같은 시간과 안정성이 나온다고 말할 수 없습니다.
- **지원 범위 밖 Node에서 돌렸습니다.** 명령이 성공했어도 2.19.0이 Node 24.11.1을 지원한다는 뜻은 아닙니다. 실제 운영에서는 패키지가 요구하는 패치 버전으로 맞춰야 합니다.
- **CLI만 확인했습니다.** Web UI와 TUI의 사용성, 요청 기록 화면, OAuth 흐름은 비교하지 않았습니다.
- **오류 두 종류가 같은 코드 5였습니다.** 자동화에서 원인을 나누려면 종료 코드 외에 JSON의 오류 코드와 본문을 저장해야 합니다.
- **성능 측정은 아닙니다.** 호출 횟수가 적고 로컬 stdio만 썼습니다. 처리량이나 지연 시간을 비교할 자료가 아닙니다.

## 적용 규칙

1. 서버를 에이전트에 연결하기 전에 `tools/list`로 이름, 설명, 필수 인수, 범위를 확인하세요.
2. 대표 정상 호출을 하나 고정하고 결과 JSON의 핵심 값을 검사하세요. 이번에는 합계 33,000을 기준값으로 썼습니다.
3. 스키마 경계값을 하나 넣으세요. 양의 정수 조건에 0을 넣으니 종료 코드 5로 잡혔습니다.
4. 서버가 반환하는 `isError:true` 경로도 따로 만드세요. 입력 검증 실패와 같은 코드 5여도 본문은 달랐습니다.
5. CI에서는 <span style="background-color: #fff59d"><strong>종료 코드와 JSON 오류 내용을 함께 보관하세요.</strong></span>
6. 패키지를 고정하고 Node 엔진 요구 조건을 먼저 확인하세요. `latest`만 고정하지 않으면 재실행 시 조건이 달라질 수 있습니다.
7. 자격 증명을 넣기 전에는 Inspector의 비밀 저장 위치를 확인하세요. 키체인이 없는 환경은 공식 보안 문서를 먼저 읽어야 합니다.

## 참고 자료

1. [MCP Inspector 공식 저장소](https://github.com/modelcontextprotocol/inspector)
2. [MCP Inspector CLI 공식 문서](https://github.com/modelcontextprotocol/inspector/blob/main/clients/cli/README.md)
3. [MCP 공식 Inspector 안내](https://modelcontextprotocol.io/docs/tools/inspector)
4. [MCP TypeScript SDK 공식 저장소](https://github.com/modelcontextprotocol/typescript-sdk)

이 글은 제가 여러 자료를 비교·정리하고 일부는 에이전트를 활용해 실행하고 확인한 내용으로 발행하였습니다.
