---
title: "AI 코딩 에이전트 코드 검색: ast-grep 0.51.4 구조 검색·일괄 수정 실측"
date: 2026-12-27
author: 한준구(코난쌤)
description: "ast-grep 0.51.4를 3,001개 JavaScript 파일에 직접 돌려 문자열 검색과 구조 검색의 일치 건수, 5회 실행 시간, var→let 일괄 수정 결과를 확인했습니다."
tags: [AI 코딩 에이전트, ast-grep, 코드 검색, 리팩터링, CLI]
draft: true
refactor_hub: dev-tools-01
refactor_status: queued
---

## 한눈에 보는 결론

- 코드 모양을 알고 찾을 때 ast-grep이 편했습니다. <span style="background-color: #fff59d"><strong><code>console.log(&#36;A)</code> 한 줄로 실제 호출 3,001건만 찾았습니다.</strong></span> 문자열과 주석에 적힌 6,003건은 결과에서 빠졌습니다.
- 같은 합성 저장소를 다섯 번 읽었을 때 중앙값은 ast-grep 42.6ms, <code>rg</code> 65.7ms였습니다. 다만 <span style="background-color: #fff59d"><strong>검색 엔진 속도 비교로 일반화할 수 없는 작은 로컬 측정</strong></span>입니다.
- <code>var &#36;A = &#36;B</code>를 <code>let &#36;A = &#36;B</code>로 바꾸는 명령은 3,000개 파일을 수정했습니다. 수정 뒤 <code>var</code> 0건, <code>let</code> 3,000건을 다시 셌습니다.
- AST는 코드를 파싱한 뒤 문법 구조로 표현한 트리입니다. 그래서 <span style="background-color: #fff59d"><strong>문자열이 같은지보다 “함수 호출인가”를 기준으로 검색</strong></span>할 수 있습니다.
- 자동 수정 전에 JSON 결과와 diff를 남겨야 합니다. 이번 테스트는 문법이 단순해서 전부 맞았지만, 스코프와 의미 보존까지 ast-grep이 증명해 주는 것은 아닙니다.

기준일은 2026년 12월 27일입니다. macOS arm64, Node.js 24.11.1에서 npm 패키지 <code>@ast-grep/cli</code> 0.51.4를 별도 샌드박스에 설치했습니다. 모델 API와 자격 증명은 사용하지 않았습니다.

## 무엇을 비교했나

이번에는 논문이나 소개 글을 요약하지 않았습니다. 공식 저장소와 문서를 읽고, 제가 만든 동일한 JavaScript 파일 묶음에서 세 가지 작업을 확인했습니다.

1. [ast-grep 공식 저장소](https://github.com/ast-grep/ast-grep): 구조 검색, 재작성, 라이선스와 설치 방법을 확인했습니다.
2. [Pattern Syntax 문서](https://ast-grep.github.io/guide/pattern-syntax.html): 일반 코드처럼 패턴을 쓰고 <code>&#36;A</code>를 한 AST 노드에 대응하는 메타 변수로 쓰는 규칙을 확인했습니다.
3. [CLI run 문서](https://ast-grep.github.io/reference/cli/run.html): <code>--json</code>, <code>--rewrite</code>, <code>--update-all</code>의 역할을 확인했습니다.
4. npm의 <code>@ast-grep/cli</code> 0.51.4: 샌드박스에 정확한 버전을 고정해 실행했습니다.

공식 저장소의 확인 당시 커밋은 <code>502c6ae</code>였습니다. 저장소는 MIT 라이선스였구요. npm 설치에는 Node.js 20 이상이 필요하다는 설명도 README에서 확인했습니다.

## 방법 비교

| 작업 | 명령 또는 패턴 | 이번 결과 | 쓰기 좋은 경우 |
|---|---|---:|---|
| 텍스트 검색 | <code>rg -n 'console\\.log\\('</code> | 9,004건 | 주석·문자열까지 넓게 훑기 |
| 구조 검색 | <code>ast-grep run -p 'console.log(&#36;A)'</code> | 3,001건 | 실제 함수 호출만 찾기 |
| 구조화 출력 | <code>--json=compact</code> | 파일·범위·메타 변수 JSON | 에이전트가 후속 검증하기 |
| 일괄 수정 | <code>-p 'var &#36;A = &#36;B' -r 'let &#36;A = &#36;B' -U</code> | 3,000개 변경 | 반복 문법을 같은 형태로 바꾸기 |
| 대화형 수정 | <code>--interactive</code> | 이번에는 실행 안 함 | 변경을 건별로 승인하기 |

텍스트 검색과 구조 검색은 대체 관계가 아닙니다. 정확한 문자열이나 설정 키를 찾을 때는 <code>rg</code>가 단순합니다. 호출식, 선언문, 특정 인자 모양처럼 문법 역할이 필요할 때 ast-grep 쪽이 불필요한 결과를 빼기 쉬웠습니다.

## 테스트 저장소와 명령

실험 폴더는 사이트 바깥의 <code>sandbox/ast-grep-structural-search-2026</code>에 만들었습니다. npm 프로젝트를 초기화하고 버전을 고정했습니다.

~~~bash
npm init -y
npm install --save-exact @ast-grep/cli@0.51.4
npx ast-grep --version
~~~

~~~text
ast-grep 0.51.4
~~~

합성 파일은 3,001개입니다. 3,000개 파일에는 실제 <code>console.log(result)</code>, 문자열 속 <code>console.log(fake)</code>, 주석 속 <code>console.log(comment)</code>를 각각 하나씩 넣었습니다. 마지막 파일에는 체인 형태와 실제 호출을 더해 경계를 봤습니다.

~~~javascript
const literal = "console.log(in-a-string)";
// console.log(in-a-comment);
logger.console.log(notTheTarget);
console.log(realCall);
~~~

실제 <code>console.log</code> 호출의 정답 수는 3,001건입니다. 텍스트에는 9,004번 나타납니다. 문구만 같은 문자열과 주석, 다른 객체에 붙은 체인 호출까지 포함한 값입니다.

구조 검색은 다음처럼 실행했습니다. <code>&#36;A</code>는 인자 위치의 AST 노드 하나를 받습니다.

~~~bash
npx ast-grep run \
  --pattern 'console.log($A)' \
  --lang javascript \
  --json=compact fixture
~~~

JSON 배열 길이는 <span style="background-color: #fff59d"><strong>정답과 같은 3,001건</strong></span>이었습니다. 문자열과 주석은 코드 노드가 아니어서 빠졌고, <code>logger.console.log(...)</code>도 패턴의 수신 객체가 달라 빠졌습니다.

![실제 호출과 구조·텍스트 검색 일치 건수](../media/ast-grep-structural-search-hands-on-2026/match-precision.png)
*그림 1. 제가 만든 3,001개 JavaScript 파일에서 실제 호출, ast-grep 구조 검색, 텍스트 검색 결과를 센 값입니다.*

## 구조 검색 결과와 실행 시간

같은 명령을 다섯 번 새 프로세스로 실행했습니다. Node.js의 <code>spawnSync</code> 앞뒤에서 경과 시간을 쟀고, 두 도구 모두 결과 전체를 메모리로 받았습니다.

| 회차 | ast-grep | rg 텍스트 검색 |
|---:|---:|---:|
| 1 | 44.1ms | 68.2ms |
| 2 | 42.6ms | 66.2ms |
| 3 | 42.7ms | 65.7ms |
| 4 | 40.1ms | 65.4ms |
| 5 | 39.0ms | 65.0ms |
| 중앙값 | 42.6ms | 65.7ms |

이 결과에서 ast-grep이 더 빨랐습니다. 그런데 ast-grep은 3,001개 JSON 항목을, <code>rg</code>는 9,004개 텍스트 줄을 반환했습니다. 출력량부터 다르기 때문에 <span style="background-color: #fff59d"><strong>파서가 텍스트 검색보다 빠르다는 결론은 내릴 수 없습니다.</strong></span>

![3,001개 파일을 다섯 번 검색한 실행 시간](../media/ast-grep-structural-search-hands-on-2026/scan-time.png)
*그림 2. 같은 파일 묶음을 새 프로세스로 다섯 번 읽은 벽시계 시간입니다. 캐시를 비우지 않은 로컬 측정입니다.*

이번에 확인한 실용적인 차이는 시간보다 결과 수였습니다. 코딩 에이전트가 9,004줄을 받은 뒤 주석과 문자열을 다시 거르는 대신, 문법 조건을 명령에 넣어 3,001건으로 줄일 수 있었습니다.

## 일괄 수정 결과

원본은 보존하고 <code>rewrite-fixture</code>로 복사했습니다. 각 파일의 <code>var result = ...</code>를 같은 구조의 <code>let</code> 선언으로 바꿨습니다.

~~~bash
npx ast-grep run \
  --pattern 'var $A = $B' \
  --rewrite 'let $A = $B' \
  --lang javascript \
  --update-all rewrite-fixture
~~~

~~~text
Applied 3000 changes
var_before=3000
var_after=0
let_after=3000
~~~

<span style="background-color: #fff59d"><strong>찾은 수와 바꾼 뒤의 역검색 수가 맞았습니다.</strong></span> 그래도 이 검사는 문법 변환 수만 확인합니다. <code>var</code>와 <code>let</code>은 스코프와 초기화 규칙이 달라 실제 저장소에서는 테스트와 타입 검사를 이어서 돌려야 합니다.

## 언제 무엇을 쓰나

코딩 에이전트가 호출식을 바꾸거나 오래된 API 모양을 찾을 때 ast-grep을 먼저 검토할 만합니다. 패턴을 실제 코드처럼 적을 수 있어서 AST 순회 스크립트를 새로 짜는 비용이 작았습니다.

정확한 에러 문구, 환경 변수, 설정 키를 찾는 작업은 텍스트 검색으로 시작하면 됩니다. 문법 구조가 필요하지 않은데 파서를 넣으면 패턴 언어와 대상 언어를 하나 더 관리하게 됩니다.

변경 대상이 적거나 의미 변화가 크면 대화형 모드가 맞습니다. 이번처럼 합성 파일의 동일한 선언 3,000개를 바꾸는 경우에는 <code>--update-all</code>이 편했지만, 운영 코드에 바로 적용할 근거는 아닙니다.

에이전트 도구로 붙일 때는 JSON 출력을 권합니다. 파일 경로, 시작·끝 위치, 매치 문자열과 메타 변수 값을 구조로 받을 수 있어 다음 단계에서 diff 범위와 허용 경로를 검사하기 쉽습니다.

## 제가 직접 확인한 것

제가 직접 npm 최신 버전을 조회하고 0.51.4를 고정 설치했습니다. 공식 저장소를 얕게 내려받아 README와 MIT 라이선스를 읽었구요. 이어 합성 파일 생성, 구조 검색, 5회 시간 측정, 일괄 수정과 역검색까지 돌렸습니다.

처음에는 “AST 파싱이 있으니 텍스트 검색보다 느릴 것”이라고 예상했습니다. 이번 실행은 반대로 나왔습니다. 결과를 확인해 보니 <code>rg</code>가 세 배 가까운 줄을 출력하고 있어 속도만 비교하면 설명이 틀어지겠더라구요.

YAML 규칙을 프로젝트 전체에 배포하거나 JavaScript 외 언어를 비교하는 실험은 하지 못했습니다. 대화형 수정도 실행하지 않았습니다. 이번에 확인한 범위는 단일 패턴 검색, JSON 출력, 단순 선언문 재작성입니다.

## 한계와 반론

- 합성 저장소입니다. 파일 크기와 문법이 거의 같아서 실제 모노레포의 언어 혼합, 생성 파일, ignore 규칙을 대표하지 못합니다.
- 시간 표본은 도구별 5회뿐입니다. OS 캐시를 비우지 않았고, CPU 고정이나 별도 벤치마크 러너도 쓰지 않았습니다.
- 출력량이 다릅니다. ast-grep 3,001건과 <code>rg</code> 9,004건을 모두 메모리로 받았으므로 엔진 자체 성능 비교가 아닙니다.
- 정답을 제가 생성 규칙으로 알고 있었습니다. 복잡한 체인, 선택적 호출, 별칭, 동적 속성 접근은 포함하지 않았습니다.
- 일괄 수정은 의미 보존을 보장하지 않습니다. <code>var</code>를 <code>let</code>으로 바꾸는 실제 마이그레이션에는 테스트, 타입 검사, 린트가 더 필요합니다.
- npm 패키지만 실행했습니다. Homebrew, Cargo, Python 배포판의 설치 결과는 확인하지 않았습니다.

## 적용 규칙

1. 먼저 찾으려는 대상을 문자열, 문법 역할, 의미 조건으로 나누세요. 문법 역할이 있을 때만 구조 검색을 넣으세요.
2. 패턴을 작은 경계 파일에 먼저 돌리고 문자열·주석·체인 호출이 포함되는지 확인하세요.
3. 에이전트에는 컬러 텍스트보다 <code>--json=compact</code> 결과를 주고, 허용 경로와 최대 매치 수를 별도로 검사하세요.
4. <span style="background-color: #fff59d"><strong>재작성 전 매치 수, 재작성 후 역검색 수, 테스트 결과를 함께 저장하세요.</strong></span>
5. <code>--update-all</code>은 원본 보존이나 깨끗한 Git 상태에서만 쓰고, 의미 변화가 크면 <code>--interactive</code>로 바꾸세요.
6. 속도는 대표 저장소에서 다시 재세요. 결과 건수와 출력 형식을 같게 맞추기 전에는 도구 순위로 해석하지 마세요.

## 참고 자료

1. [ast-grep 공식 저장소](https://github.com/ast-grep/ast-grep)
2. [ast-grep Pattern Syntax](https://ast-grep.github.io/guide/pattern-syntax.html)
3. [ast-grep CLI run 옵션](https://ast-grep.github.io/reference/cli/run.html)
4. [npm @ast-grep/cli](https://www.npmjs.com/package/@ast-grep/cli)

이 글은 제가 여러 자료를 비교·정리하고 일부는 에이전트를 활용해 실행하고 확인한 내용으로 발행하였습니다.
