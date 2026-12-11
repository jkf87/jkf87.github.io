---
title: "AI 코딩 에이전트에 저장소를 넣기 전: Repomix 1.19 실측 가이드"
date: 2026-12-10
author: 한준구(코난쌤)
description: "Repomix 1.19.0으로 작은 저장소를 직접 묶어 토큰 수, 압축, 파일 선택, 비밀값 검사, 토큰 예산 차단을 확인했습니다."
tags: [AI 코딩 에이전트, Repomix, 컨텍스트 관리, 개발 도구]
draft: true
refactor_hub: coding-agents-05
refactor_status: queued
---

## 한눈에 보는 결론

- Repomix는 저장소를 AI가 읽기 쉬운 한 파일로 묶어 줍니다. 제가 만든 6개 파일짜리 실험 저장소는 기본 설정에서 <span style="background-color: #fff59d"><strong>720토큰</strong></span>이었습니다.

- 구조만 볼 때는 <code>--compress</code>가 맞았습니다. 같은 입력이 <span style="background-color: #fff59d"><strong>586토큰으로 18.6% 줄었지만</strong></span>, 함수 구현과 테스트 본문은 빠졌습니다.

- 작은 저장소에서도 <code>--include 'src/**'</code>의 효과가 더 컸습니다. 6개 파일을 2개로 줄이자 <span style="background-color: #fff59d"><strong>532토큰</strong></span>이 됐어요.

- 비밀값 검사는 작동했습니다. 가짜 GitHub 토큰을 넣은 파일은 경로만 남고 내용은 빠졌습니다. 그래도 <span style="background-color: #fff59d"><strong>출력 파일을 직접 읽기 전에는 공유하면 안 됩니다.</strong></span>

- 출력 파일을 입력 폴더 안에 두면 다음 실행에서 다시 읽힐 수 있습니다. 실험 중 압축 결과가 오히려 커진 원인이 이거였구요. 출력은 대상 폴더 밖에 두거나 ignore 규칙에 넣어야 합니다.

기준일은 2026년 12월 10일입니다. macOS에서 Node.js 24.11.1, npm 11.6.2, Repomix 1.19.0을 썼습니다.

![Repomix 모드별 토큰 비교](../media/repomix-ai-coding-agent-context-guide-2026/repomix-token-comparison.png)
*그림 1. 같은 실험 저장소를 네 설정으로 묶은 결과입니다. 제가 직접 실행한 수치로 그렸습니다.*

## 무엇을 비교했나

Repomix 하나를 네 방식으로 실행했습니다. 비교 대상은 기본 XML, 코드 구조 압축, 주석·빈 줄 제거, <code>src</code> 폴더만 포함하기입니다. 여기에 비밀값 검사와 토큰 예산 제한을 따로 확인했습니다.

실험 저장소에는 주문 금액 함수 2개, 원화 포매터 1개, 테스트 2개, README, <code>package.json</code>, <code>.gitignore</code>가 있습니다. <code>.env</code>와 <code>dist/</code>도 만들었지만 <code>.gitignore</code>에 넣었습니다. 기능 비교에 필요한 만큼만 만든 작은 저장소예요.

Repomix 공식 문서는 <code>--compress</code>가 Tree-sitter로 함수 시그니처, 타입, 클래스 구조를 남기고 구현 세부를 덜어낸다고 설명합니다. 공식 문서도 이 기능을 실험적 기능으로 표시합니다. 비밀값 검사는 Secretlint를 쓰며 기본으로 켜져 있습니다.

| 실행 방식 | 포함 파일 | 총 토큰 | 기본 대비 | 남는 내용 |
|---|---:|---:|---:|---|
| 기본 XML | 6 | 720 | 기준 | 코드, 테스트, 문서 |
| <code>--compress</code> | 6 | 586 | -18.6% | 함수 이름과 시그니처 중심 |
| 주석·빈 줄 제거 | 6 | 721 | +0.1% | 구현과 테스트 유지 |
| <code>--include 'src/**'</code> | 2 | 532 | -26.1% | <code>src</code> 코드만 유지 |

주석 제거 결과가 1토큰 늘어난 차이는 측정 단위와 출력 포맷이 만든 수준입니다. 이 작은 샘플에서는 절감 효과가 없었다고 보는 편이 맞습니다. 저장소 전체에 긴 주석이 많으면 결과가 달라질 수 있어요.

## 방법 비교

기본 XML은 파일 트리, 요약, 각 파일 내용을 한 문서에 넣습니다. AI 코딩 에이전트에게 작은 저장소 전체를 설명할 때 가장 단순합니다. 대신 테스트, 문서, 설정 파일까지 한 번에 들어가므로 저장소가 커지면 문맥 예산을 빨리 씁니다.

구조 압축에서 <code>--compress</code>는 <code>orderTotal(items, discountRate = 0)</code> 같은 함수 모양은 남기고 함수 내부 계산을 덜어냈습니다. 테스트 파일은 토큰 집계에서 0으로 나왔습니다. 아키텍처나 공개 API를 훑을 때는 맞지만, 버그를 찾거나 테스트가 보장하는 동작을 확인할 때는 부족합니다.

주석과 빈 줄 제거에는 <code>--remove-comments --remove-empty-lines</code>를 함께 썼습니다. 소스 파일 자체는 줄었지만 Repomix의 파일 트리와 안내문은 그대로라 전체 토큰은 720에서 721이 됐습니다. 작은 입력에서는 고정 오버헤드가 더 크게 보인다는 뜻이죠.

파일 범위 제한에서 <code>--include 'src/**'</code>는 README, 테스트, 패키지 설정을 빼고 소스 2개만 묶었습니다. 총 토큰은 532였습니다. 이번 측정에서는 <span style="background-color: #fff59d"><strong>압축보다 파일 범위를 먼저 줄이는 편이 134토큰 더 절약됐습니다.</strong></span>

## 실행 결과

먼저 기능이 정상인 실험 저장소인지 Node 내장 테스트로 확인했습니다.

~~~bash
node --test
~~~

~~~text
✔ applies a discount
✔ rejects excessive discount
ℹ tests 2
ℹ pass 2
ℹ fail 0
~~~

그다음 출력 경로를 입력 폴더 밖으로 고정하고 네 명령을 실행했습니다.

~~~bash
npx --yes repomix . -o /tmp/repomix-results/default.xml --style xml --token-count-tree

npx --yes repomix . -o /tmp/repomix-results/compressed.xml --style xml --compress --token-count-tree

npx --yes repomix . -o /tmp/repomix-results/no-comments.md --style markdown \
  --remove-comments --remove-empty-lines --token-count-tree

npx --yes repomix . -o /tmp/repomix-results/src-only.xml --style xml \
  --include 'src/**' --token-count-tree
~~~

~~~text
default.xml      Total Files: 6   Total Tokens: 720
compressed.xml   Total Files: 6   Total Tokens: 586
no-comments.md   Total Files: 6   Total Tokens: 721
src-only.xml     Total Files: 2   Total Tokens: 532
~~~

<code>--token-budget 600</code>도 걸어 봤습니다. 비밀값 테스트 파일을 추가한 뒤 총량이 724토큰이 되자 종료 코드 1을 돌려줬습니다.

~~~bash
npx --yes repomix . -o /tmp/repomix-results/budget.xml \
  --style xml --token-budget 600 --quiet
~~~

~~~text
✖ Packed output exceeds the token budget: 724 > 600 tokens.
Reduce the output with --compress, narrow the scope with
--include/--ignore, or raise --token-budget.
~~~

CI나 에이전트 하네스에서는 이 종료 코드를 이용하면 됩니다. 문맥 한도를 넘은 묶음을 다음 단계로 보내지 않고 멈출 수 있어요.

## 언제 무엇을 쓰나

- 저장소의 파일 구성과 API 표면을 먼저 볼 때는 <code>--compress</code>가 맞습니다. 구현을 고칠 단계에서는 압축을 끄고 관련 폴더만 남겨 다시 묶으세요.
- 버그와 테스트 실패를 함께 볼 때는 기본 출력에 <code>--include 'src/**,tests/**'</code>처럼 구현과 테스트를 같이 넣는 편이 낫습니다.
- 큰 저장소는 <code>--token-count-tree</code>로 큰 파일을 찾고 <code>--include</code>나 <code>--ignore</code>를 먼저 조정하세요. 이번 실험에서도 범위 제한이 압축보다 더 많이 줄였습니다.
- 자동화에서는 <code>--token-budget</code>을 넣으세요. <span style="background-color: #fff59d"><strong>예산을 넘으면 출력은 생겨도 프로세스는 실패 코드로 끝났습니다.</strong></span>
- 원격 저장소를 바로 묶을 때는 <code>--remote-trust-config</code>를 쉽게 켜지 마세요. 공식 보안 문서에 따르면 JavaScript·TypeScript 설정 파일과 입력 프로세서는 명령을 실행할 수 있습니다.

## 제가 직접 확인한 것

처음에는 출력 파일을 실험 저장소 안에 만들었습니다. 기본 실행 뒤 <code>--compress</code>를 돌리자 압축 결과가 1,318토큰으로 늘었어요. 파일 트리를 보니 앞서 만든 <code>default.xml</code> 719토큰이 다음 입력에 포함돼 있었습니다.

출력 네 개를 지우고 <code>/tmp/repomix-results/</code>로 경로를 옮겨 다시 돌렸습니다. 그제야 기본 720, 압축 586이라는 비교가 나왔습니다. <span style="background-color: #fff59d"><strong>같은 폴더에서 반복 실행할 때 출력 파일의 재입력 여부를 먼저 확인해야 합니다.</strong></span>

비밀값 검사는 실제 자격 증명 대신 일부러 만든 가짜 GitHub 형식 토큰으로 확인했습니다. <code>src/secrets.js</code> 경로는 디렉터리 구조에 남았지만 <code>&lt;files&gt;</code> 구역에는 내용이 없었고, 가짜 토큰 문자열도 출력에서 검색되지 않았습니다.

<code>.env</code>와 <code>dist/</code>는 <code>.gitignore</code>에 넣었습니다. 기본 실행의 파일 수는 6개였고 두 경로의 내용은 없었습니다. 공식 문서가 말하는 Git-aware 동작과 맞았습니다.

Repomix 저장소도 얕게 클론해 1.19.0 릴리스 노트와 영어 문서를 읽었습니다. 릴리스 노트에는 압축 정확도 개선, 이전 분할 출력의 재입력 방지, MCP 비밀값 검사 강화가 적혀 있었습니다. 이번 글의 수치는 공식 예제에서 가져오지 않았습니다. 제가 만든 저장소에서 직접 잰 값입니다.

![Repomix 안전한 패킹 순서](../media/repomix-ai-coding-agent-context-guide-2026/repomix-safe-packing-flow.png)
*그림 2. 파일 선택부터 토큰 예산 차단까지 제가 확인한 순서로 정리했습니다.*

## 한계와 반론

- 파일이 6개뿐인 작은 실험입니다. 720에서 586으로 줄어든 비율을 실제 대형 저장소에 그대로 적용할 수 없습니다.
- JavaScript만 확인했습니다. Repomix 1.19.0은 여러 언어의 압축 정확도를 고쳤지만 Python, Rust, Java 결과는 이번에 다시 재지 않았습니다.
- 비밀값 검사는 가짜 GitHub 토큰 한 종류로만 봤습니다. <span style="background-color: #fff59d"><strong>검사가 통과했다는 사실은 출력에 비밀이 전혀 없다는 보증이 아닙니다.</strong></span>
- 주석 제거는 이 샘플에서 토큰을 줄이지 못했습니다. 긴 문서 주석이 많은 저장소에서는 절감 폭이 달라질 수 있습니다.
- AI 모델에 결과를 실제로 넣어 정답률이나 수정 성공률을 비교하지 않았습니다. 이번 확인 범위는 파일 선택, 출력 내용, 토큰 수, 보안 검사, 종료 코드입니다.

## 적용 규칙

1. 출력은 입력 저장소 밖에 두거나 <code>.repomixignore</code>에 명시하세요. 반복 실행에서 이전 결과가 다시 들어오는 일을 막아야 합니다.
2. 먼저 <code>--include</code>로 작업 범위를 줄이고, 구조만 필요할 때 <code>--compress</code>를 추가하세요.
3. 버그 수정 요청에는 구현 파일과 관련 테스트를 같이 넣으세요. 압축 결과만으로는 테스트 본문을 확인할 수 없습니다.
4. 자동 실행에는 <code>--token-budget</code>을 넣고 종료 코드 1에서 다음 단계를 멈추세요.
5. Secretlint 검사는 켜 두되 생성된 묶음에서 토큰, 키, 내부 URL을 한 번 더 검색하세요.
6. 원격 저장소 설정은 실행 가능한 코드로 취급하세요. 검토하지 않은 저장소에는 <code>--remote-trust-config</code>를 쓰지 않는 편이 안전합니다.

## 자주 묻는 질문

Repomix 결과를 그대로 AI 코딩 에이전트에 넣어도 되나요? 작은 저장소라면 가능합니다. 다만 먼저 출력에서 비밀값과 불필요한 파일을 확인해야 합니다. 큰 저장소는 토큰 트리를 보고 범위를 줄이는 편이 낫습니다.

<code>--compress</code>를 항상 켜면 되나요? 구조 탐색에는 유용합니다. 구현 로직과 테스트 동작이 필요한 수정 작업에서는 관련 폴더를 좁힌 기본 출력을 쓰세요.

보안 검사가 통과하면 안전한가요? 통과만으로는 부족합니다. 이번 가짜 토큰은 걸러졌지만 모든 사내 식별자와 새 토큰 형식을 보장하지 않습니다. 출력 검토가 마지막 단계입니다.

토큰이 너무 많으면 어떻게 멈추나요? <code>--token-budget &lt;숫자&gt;</code>를 넣으면 됩니다. 이번 실행에서는 724토큰이 600 예산을 넘자 종료 코드 1이 나왔습니다.

## 참고 자료

1. [Repomix 공식 저장소](https://github.com/yamadashy/repomix)
2. [Repomix 코드 압축 문서](https://repomix.com/guide/code-compress)
3. [Repomix 보안 문서](https://repomix.com/guide/security)
4. [Repomix 명령줄 옵션](https://repomix.com/guide/command-line-options)
5. [Repomix 1.19.0 릴리스](https://github.com/yamadashy/repomix/releases/tag/v1.19.0)

이 글은 제가 여러 자료를 비교·정리하고 일부는 에이전트를 활용해 실행하고 확인한 내용으로 발행하였습니다.
