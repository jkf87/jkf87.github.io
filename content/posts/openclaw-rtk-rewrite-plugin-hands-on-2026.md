---
title: "OpenClaw 셸 출력 줄이기: RTK 1.4 플러그인 재작성 규칙 실측"
date: 2026-12-25
author: 한준구(코난쌤)
description: "OpenClaw용 RTK 1.4.0 플러그인을 격리 프로필에 올리고, 어떤 exec 명령을 재작성하며 JSON과 git 출력이 얼마나 줄었는지 직접 확인했습니다."
tags: [OpenClaw, RTK, AI 에이전트, 컨텍스트 관리, CLI]
draft: true
refactor_hub: dev-tools-01
refactor_status: queued
---

## 한눈에 보는 결론

- OpenClaw용 RTK 플러그인은 exec 직전에 명령을 바꿉니다. 이번 확인에서 <code>git status</code>는 <code>rtk git status</code>로, <code>cat sample.json</code>은 <code>rtk read sample.json</code>으로 바뀌었습니다.
- 300개 레코드 JSON은 37,995바이트에서 148바이트로 줄었습니다. <span style="background-color: #fff59d"><strong>이번 입력에서는 99.6% 감소</strong></span>했습니다.
- 짧은 <code>git status --short</code>는 1,040바이트에서 1,039바이트였습니다. <span style="background-color: #fff59d"><strong>명령이 재작성돼도 출력 감소는 거의 없었습니다.</strong></span>
- 리디렉션과 명령 치환이 든 명령은 재작성하지 않았습니다. 파일로 보내는 명령과 <code>$(...)</code>가 든 명령은 RTK가 종료 코드 1로 넘겼습니다.
- 공식 플러그인 폴더를 OpenClaw CLI로 바로 설치하면 패키지 메타데이터 오류가 났습니다. 수동 복사한 격리 프로필에서는 활성화됐지만 출처 검증 경고가 남았습니다.

기준일은 2026년 12월 25일입니다. macOS arm64에서 OpenClaw 2026.10.10과 RTK 1.4.0을 썼구요. 모델 API와 자격 증명은 사용하지 않았습니다.

## 무엇을 확인했나

RTK는 셸 출력에서 반복 문구와 긴 구조를 줄여 AI 에이전트가 읽는 컨텍스트를 아끼는 CLI입니다. 이번에는 RTK 자체 필터보다 OpenClaw 플러그인 경계에 초점을 맞췄어요.

1. 공식 저장소의 OpenClaw 플러그인 소스, 명세, README를 읽었습니다.
2. 실제 운영 프로필을 건드리지 않고 <code>blogrtktest</code>라는 OpenClaw 격리 프로필을 만들었습니다.
3. <code>rtk rewrite</code>에 여덟 가지 명령 형태를 넣어 재작성 결과와 종료 코드를 기록했습니다.
4. 수정 파일 40개와 미추적 파일 20개가 있는 합성 저장소, 레코드 300개짜리 JSON을 만들었습니다.
5. 원본 명령과 RTK 명령의 출력 바이트를 같은 입력에서 비교했습니다.

이 테스트는 명령을 고르는 모델의 정확도를 재지 않습니다. 플러그인이 명령을 받았을 때 어디까지 바꾸고, 바뀐 명령의 출력이 얼마나 줄어드는지만 봅니다.

## 방법 비교

| 확인 항목 | 원본 | 플러그인 쪽 결과 | 이번 해석 |
|---|---|---|---|
| Git 상태 | <code>git status</code> | <code>rtk git status</code>, 종료 0 | 재작성 대상 |
| JSON 읽기 | <code>cat sample.json</code> | <code>rtk read sample.json</code>, 종료 0 | 재작성 대상 |
| 검색 | <code>rg ready src</code> | <code>rtk rg ready src</code>, 종료 0 | 재작성 대상 |
| 파이프 | <code>git status \| head -5</code> | 첫 단계만 RTK로 변경 | 파이프 앞 명령 재작성 |
| 파일 리디렉션 | <code>git status &gt; out.txt</code> | 출력 없음, 종료 1 | 원문 실행 쪽으로 넘김 |
| 명령 치환 | <code>echo $(git status)</code> | 출력 없음, 종료 1 | 원문 실행 쪽으로 넘김 |
| 미지원 명령 | <code>uname -a</code> | 출력 없음, 종료 1 | 필터가 없어서 넘김 |

여기서 종료 1은 셸 명령 실패가 아닙니다. <code>rtk rewrite</code>가 “제가 바꿀 명령이 아니니 호스트가 원래 명령을 처리하세요”라고 알려 주는 값입니다. 실제 플러그인은 이 경우 exec 입력을 손대지 않아요.

## 설치 경로에서 확인한 결과

먼저 Homebrew의 stable이 1.4.0인지 확인하고, 기존 1.3.0을 올렸습니다.

~~~bash
brew info rtk
brew upgrade rtk
rtk --version
~~~

~~~text
rtk 1.4.0
~~~

RTK 공식 저장소는 샌드박스에 얕게 내려받았습니다. OpenClaw README는 플러그인 폴더를 확장 디렉터리에 복사하거나 CLI로 설치하는 두 경로를 안내합니다.

CLI 설치부터 격리 프로필에서 실행했습니다.

~~~bash
openclaw --profile blogrtktest plugins install \
  --force --accept-capabilities ./openclaw
~~~

이 명령은 <span style="background-color: #fff59d"><strong>package.json에 openclaw.extensions가 없다는 오류</strong></span>로 끝났습니다. 현재 OpenClaw 설치기가 요구하는 항목이 RTK 저장소의 플러그인 package.json에 없었습니다.

README의 수동 설치 경로도 같은 격리 프로필에 적용했습니다. index.ts와 플러그인 명세만 프로필 확장 폴더로 복사하고 플러그인을 켰습니다.

~~~bash
openclaw --profile blogrtktest config set \
  plugins.entries.rtk-rewrite.enabled true
openclaw --profile blogrtktest plugins inspect rtk-rewrite
~~~

검사 결과는 <code>Status: enabled</code>, 형식은 <code>openclaw</code>, 버전은 1.0.0으로 나왔습니다. 훅 전용 플러그인은 지원되는 호환 경로라는 안내도 확인했습니다.

다만 OpenClaw는 수동 복사된 플러그인의 설치 출처를 검증하지 못했습니다. <code>plugins doctor</code>는 <code>record-missing</code> 경고와 종료 코드 1을 냈습니다. <span style="background-color: #fff59d"><strong>활성화와 신뢰 확인은 별개였습니다.</strong></span>

격리 Gateway도 시작해 봤습니다. 모델 자격 증명은 넣지 않았고, 테스트 프로필의 로컬 Gateway만 부팅했습니다. 실제 운영 Gateway와 설정은 바꾸지 않았습니다.

## 명령 재작성 결과

플러그인 소스는 <code>before_tool_call</code> 훅에서 <code>rtk rewrite</code>를 호출하는 얇은 연결부였습니다. 그래서 같은 환경 변수와 명령을 직접 넣어 반환값을 기록했습니다.

~~~bash
RTK_REWRITE_HOST=openclaw rtk rewrite -- "git status"
RTK_REWRITE_HOST=openclaw rtk rewrite -- "cat sample.json"
~~~

~~~text
rtk git status
rtk read sample.json
~~~

OpenClaw 호스트 변수를 빼고 실행한 두 명령은 같은 문자열을 출력하면서 종료 코드 3을 냈습니다. 변수를 넣으면 종료 코드가 0으로 바뀌었습니다.

공식 문서 설명과도 맞습니다. OpenClaw가 자체 실행 승인 정책을 적용하므로, Claude Code 설정에서 아무 규칙도 맞지 않아 생기는 기본 질문은 RTK가 중복으로 만들지 않습니다. <span style="background-color: #fff59d"><strong>명시한 deny와 ask 규칙까지 없애는 기능은 아닙니다.</strong></span>

![RTK 1.4.0 명령 재작성 매트릭스](../media/openclaw-rtk-rewrite-plugin-hands-on-2026/rewrite-matrix.png)
*그림 1. 같은 컴퓨터에서 OpenClaw 호스트 변수를 넣고 기록한 명령별 출력과 종료 코드입니다.*

파이프가 있으면 첫 단계는 바뀌었습니다. <code>git status | head -5</code>가 <code>rtk git status | head -5</code>가 됐습니다. 반면 파일 리디렉션과 명령 치환은 출력 없이 종료 1이었습니다.

이 구분은 안전 쪽에서 중요합니다. 플러그인이 복잡한 셸 문자열의 의미를 다시 조립해 실행하지 않고, 확실히 처리하는 형태만 바꿉니다. 그 밖의 명령은 OpenClaw 원래 정책과 실행기로 돌아가죠.

## 출력 감소 결과

수정 파일 40개와 미추적 로그 20개를 만든 뒤 짧은 Git 상태를 비교했습니다. 원본은 1,040바이트, RTK는 1,039바이트였습니다.

~~~bash
git status --short | wc -c
rtk git status --short | wc -c
~~~

짧은 상태 형식에는 설명 문구가 거의 없습니다. RTK가 경로를 버리지 않았기 때문에 줄일 부분도 없었습니다. <span style="background-color: #fff59d"><strong>이미 압축된 명령에는 이득이 작았습니다.</strong></span>

JSON에서는 차이가 컸습니다. id, 이름, 상태, 설명을 가진 합성 레코드 300개를 만들고 원문과 구조 요약을 쟀습니다.

~~~bash
cat sample.json | wc -c
rtk json sample.json | wc -c
~~~

~~~text
37995
148
~~~

RTK 출력은 배열 길이, 객체 키, 값 형식을 12줄로 보여 줬습니다. 구조를 파악하기에는 충분했지만 300개 값은 보이지 않았습니다. 특정 레코드 검증이나 합계 계산에는 jq로 필요한 필드를 직접 고르는 편이 맞습니다.

![원본과 RTK 출력 바이트 비교](../media/openclaw-rtk-rewrite-plugin-hands-on-2026/output-bytes.png)
*그림 2. 같은 합성 입력에서 원본과 RTK 1.4.0 출력 파일 크기를 잰 값입니다. 세로축은 로그 척도입니다.*

RTK의 전역 <code>gain</code>에는 이번 실행을 포함해 12개 명령, 입력 추정 25.4K 토큰, 출력 7.4K 토큰, 절감 72.1%가 표시됐습니다. 이전 RTK 테스트 일부가 함께 들어 있으므로 이번 플러그인만의 성과로 쓰지 않았습니다.

## 언제 무엇을 쓰나

OpenClaw 에이전트가 큰 JSON과 긴 테스트 출력을 자주 읽으면 플러그인을 검토할 이유가 있습니다. 이번 JSON은 99.6% 줄었구요. 첫 화면에서 구조만 보고 필요한 값은 별도 명령으로 좁힐 수 있습니다.

짧은 출력 옵션을 이미 쓰면 먼저 실제 바이트를 재세요. 이번 Git 상태는 1바이트만 줄었습니다. 재작성 여부와 절감률은 같은 지표가 아닙니다.

승인 정책을 운영 중이면 규칙이 재작성 전후 어느 명령을 보는지 확인해야 합니다. 공식 문서상 OpenClaw exec 정책은 바뀐 <code>rtk ...</code> 형태를 보고, 더 이른 trusted tool policy는 원래 명령을 봅니다.

출처 경고 없는 설치가 필요하면 현재 저장소 폴더를 그대로 CLI 설치하는 경로는 기다리는 편이 낫습니다. 수동 복사는 동작 확인에는 쓸 수 있었지만 설치 이력 검증 경고가 남았습니다.

파일 리디렉션과 명령 치환을 많이 쓰면 재작성되지 않는 비율이 높아질 수 있습니다. 설치 전 대표 명령 목록으로 <code>rtk rewrite</code> 결과를 먼저 세어 보는 게 좋습니다.

## 제가 직접 확인한 것

제가 먼저 RTK 1.4.0 업그레이드와 공식 저장소 코드 확인을 해 봤습니다. 이어 OpenClaw 격리 프로필 설치, 수동 로드, 재작성 매트릭스 실행, 합성 저장소 출력 측정까지 순서대로 해 봤습니다.

실제 운영 중인 OpenClaw 프로필에는 플러그인을 설치하지 않았습니다. 테스트 프로필 아래에서만 파일을 복사했고, Gateway도 그 프로필로 시작했습니다. 플러그인 목록과 상세 검사에서 활성 상태를 확인했습니다.

Gateway 안에서 모델이 exec를 고르게 하는 종단 실험은 못 했습니다. 격리 프로필에 모델 자격 증명을 넣지 않았기 때문입니다. 대신 플러그인 소스가 그대로 위임하는 <code>rtk rewrite</code>를 같은 환경 변수로 호출했습니다.

직접 돌려 보니 설치 문서보다 먼저 걸린 것은 패키징 메타데이터였습니다. 또 재작성 성공과 출력 절감이 같은 뜻이 아니라는 점도 분명했습니다. <span style="background-color: #fff59d"><strong>JSON은 크게 줄었지만 짧은 Git 상태는 그대로였습니다.</strong></span>

## 한계와 반론

- 종단 모델 호출이 없습니다. 훅 뒤 실제 exec까지 이어지는 한 세션을 캡처하지 못했습니다. 플러그인 로드와 위임 대상 명령을 나눠 확인했습니다.
- 합성 입력입니다. JSON 300개와 작은 Git 저장소 결과를 실제 모노레포 절감률로 확대할 수 없습니다.
- 바이트를 쟀습니다. 모델별 토크나이저와 프롬프트 캐시 비용은 계산하지 않았습니다.
- 보안 경계를 인증하지 않았습니다. deny 우회 변형이나 복합 셸 문법 전체를 공격한 테스트가 아닙니다.
- 수동 설치 경고가 남았습니다. 출처 레코드가 없는 상태라 운영 프로필 적용을 권할 근거가 부족합니다.
- 전역 집계가 섞였습니다. 72.1%는 이번 실험만의 수치가 아니므로 핵심 비교에서 제외했습니다.

## 적용 규칙

1. 운영 프로필에 넣기 전에 별도 프로필로 <code>plugins inspect</code>와 <code>plugins doctor</code>를 실행하세요.
2. <code>rtk rewrite</code>에 팀의 대표 명령을 넣고, 종료 0인 비율과 바뀐 문자열을 먼저 저장하세요.
3. 재작성된 명령은 출력 바이트와 필요한 정보 보존을 함께 확인하세요.
4. JSON 구조 탐색에는 RTK 요약을 쓰고, 값 검증은 jq나 전용 스크립트로 다시 읽으세요.
5. OpenClaw 실행 정책이 바뀐 <code>rtk ...</code> 명령에도 맞는지 확인하세요.
6. 리디렉션과 명령 치환은 원문으로 실행된다고 보고 기존 승인 정책을 유지하세요.
7. <span style="background-color: #fff59d"><strong>doctor 경고가 남으면 운영 적용보다 공식 패키지 수정을 먼저 기다리세요.</strong></span>

## 참고 자료

1. [RTK 공식 저장소](https://github.com/rtk-ai/rtk)
2. [RTK OpenClaw 플러그인 README](https://github.com/rtk-ai/rtk/blob/master/openclaw/README.md)
3. [RTK 명령 재작성 구현 설명](https://github.com/rtk-ai/rtk/blob/master/src/hooks/README.md)
4. [OpenClaw 플러그인 문서](https://docs.openclaw.ai/plugin)
5. [OpenClaw 플러그인 CLI 문서](https://docs.openclaw.ai/cli/plugins)

이 글은 제가 여러 자료를 비교·정리하고 일부는 에이전트를 활용해 실행하고 확인한 내용으로 발행하였습니다.
