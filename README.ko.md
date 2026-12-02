# Socrates

[![Version](https://img.shields.io/badge/version-2.2.1-blue)](./package.json)
[![CI](https://github.com/jiyeongjun/socrates-protocol/actions/workflows/test.yml/badge.svg)](https://github.com/jiyeongjun/socrates-protocol/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)

[English](./README.md)

Socrates는 Codex와 Claude Code에서 자연어 의도를 코드까지 일관되게 연결하는 스킬입니다. 기존 맥락을 조사하고, 결과를 바꾸는 빈칸에 질문하고, 요구사항과 설계를 교차 확인한 뒤 합의한 범위를 구현하고 검증합니다. 개념·코드·트레이드오프·장애 원인을 설명하는 **시각화 우선 학습 스킬**의 역할도 유지합니다.

## Socrates Slop

Codex에서는 `$socrates-slop 이 diff 봐줘`, Claude Code에서는 `/socrates-slop 이 diff 봐줘`로 불필요한 복잡성, 혼동을 주는 이름과 약어, 깨지기 쉬운 테스트를 검토합니다. 코드 위치, 실제 문제, 더 단순한 대안을 함께 제시합니다. 근거 있는 지적이 없으면 0건으로 마칩니다. [스킬 원본](reference/socrates-slop/SKILL.md) · [Claude Code 검증 결과](evals/reports/2026-12-02-socrates-slop.md)

## Socrates Interview

내 계획에서 놓친 전제를 질문으로 짚어 보고 싶을 때 Codex에서는 `$socrates-interview`, Claude Code에서는 `/socrates-interview`를 사용합니다. 코드나 문서로 알 수 있는 사실은 먼저 확인하고, 앞선 답에 따라 다음 질문을 고릅니다. 아이디어만 있어도 시작할 수 있고, 마칠 때는 결정한 내용과 아직 열린 쟁점을 정리합니다.

예를 들어 `$socrates-interview 워크숍 취소석을 대기자에게 알리고 싶어. 배정 방침을 정할 수 있게 인터뷰해줘.`라고 해 보세요. 맨 앞 사람에게 20분간 기회를 줄지, 대기자 모두에게 동시에 알릴지에 따라 좌석을 받을 사람이 달라집니다. 알림 문구를 다듬기 전에 짚을 만한 질문입니다. [스킬 원본과 설계 근거](reference/socrates-interview/SKILL.md) · [Claude Code 실험 결과](evals/reports/2026-11-19-socrates-interview.md)

## Socrates Step: 한 단계씩 합의하며 구현하기

`$socrates-step`(Codex) 또는 `/socrates-step`(Claude Code)은 다음 작은 동작을 제안하고 확인받은 뒤 테스트·구현·구조 점검을 진행합니다. 결과와 다음 제안을 함께 보여주며, 전체 범위를 명시적으로 맡기면 그 범위는 재확인 없이 이어갑니다. 사용자가 직접 지정한 작은 구현 요청도 해당 단계의 승인으로 보되, 매번 먼저 확인하라는 명시적인 요청은 우선합니다.

Step은 테스트를 쓸 때 실제로 잡아야 할 오동작을 고르고, 구현할 때 기존 코드가 보장하는 조건과 도메인 용어를 재사용합니다. 래퍼를 추가할 때는 그 래퍼가 맡을 구체적인 역할을 확인합니다. [구현 검증 기록](evals/reports/2026-12-02-socrates-slop.md#preventing-slop-during-step-implementation)

Socrates가 요구사항과 설계를 정렬하고, Socrates Step이 구현 중에도 정렬을 이어갑니다. 두 스킬은 독립적으로 사용할 수 있습니다. 큰 목표는 현재 코드와 제약을 조사해 첫 번째 유용한 동작으로 나눕니다. 첫 구현, 기능 추가, 버그 수정, 리팩터링, 성능 개선에 적용하며 설명만 요청한 경우에는 구현을 시작하지 않습니다.

```text
목표와 현재 코드 확인 → 작은 동작 제안 → 사용자 확인
    → 테스트·최소 구현 → 필요한 구조 정리 → 결과와 다음 제안
```

예: `$socrates-step 이 할 일 앱을 팀 업무 도구로 키우고 싶어.` 또는 `$socrates-step 승인한 완료 처리 범위는 다시 묻지 말고 끝까지 구현해줘.`

확인 전에는 코드·테스트·설정을 수정하지 않습니다. 승인된 단계 안의 테스트와 내부 정리는 이어서 수행합니다. 리팩터링은 실제로 다음 변경을 어렵게 만드는 구조가 있을 때만 합니다. [스킬 원본](reference/socrates-step/SKILL.md), [적용 예시](reference/socrates-step/references/worked-cases.md), [출처와 설계 판단](reference/socrates-step/references/sources.md)을 참고하세요. Kent Beck의 공개 자료를 참고한 독립적인 스킬이며 공식 배포물이 아닙니다.

## Socrates Setup: 프로젝트 코딩 지침 설정

`$socrates-setup`(Codex) 또는 `/socrates-setup`(Claude Code)은 저장소를 확인해 공통·프론트엔드·백엔드 코딩 지침을 적절한 범위의 지침 파일에 작성합니다. 기존 규칙을 보존하고, 다시 실행해도 같은 규칙을 중복해서 추가하지 않습니다. 스택을 정하지 않은 빈 저장소에서도 프레임워크나 제품 코드를 만들지 않고 지침을 설정할 수 있습니다.

순수함수와 책임이 응집된 컴포넌트를 조합하는 구성을 선호합니다. 백엔드 서비스는 유스케이스를 조율하고, 의존성이나 수명주기 관리가 필요할 때 클래스 컴포넌트를 활용합니다. 프론트는 기존 프레임워크의 상태·부수효과 관리 수단을 사용합니다. 분리는 흐름을 읽기 쉽게 만들 때 적용하며, 함수마다 파일이나 계층을 만들지 않습니다. KISS·YAGNI·SOLID는 구체적인 판단 기준으로 반영하고 기존 구조의 전면 재편을 요구하지 않습니다.

예: `$socrates-setup 이 모노레포의 공통·프론트·백엔드 코딩 지침을 설정해줘.` 프론트나 백엔드만 지정할 수도 있습니다. 지침 문서만 변경하며, 일반 작업에 Socrates Step의 단계별 승인이나 엄격한 테스트 선행을 강제하지 않습니다. [스킬 원본](reference/socrates-setup/SKILL.md)과 [검증 기록](evals/reports/2026-11-05-socrates-setup.md)을 참고하세요.

로컬 소스 설치는 Socrates, Socrates Interview, Socrates Step, Socrates Setup, Socrates Slop을 함께 설치합니다. 기존 릴리스 태그에는 새 스킬이 포함되지 않을 수 있습니다.

## 코딩 요청을 정렬하는 흐름

```text
요청 → 코드와 맥락 조사 → 중요한 미결정 사항 확인
    → 역질문과 답변 반영 → 동작과 완료 조건 합의
    → 필요한 다이어그램 교차 확인 → 최종 확인
    → 구현 → 합의한 동작 검증
```

LLM이 자신이 이해한 요구사항을 제시하고 사용자가 수정합니다. 사용자에게 구현 개념을 퀴즈로 묻지 않습니다. 기존 코드에서 알 수 있는 사실은 직접 조사하고, 답에 따라 동작·범위·데이터 의미·실패 처리·중요한 설계 제약이 달라지는 부분을 질문합니다. 합의한 동작 안의 내부 구현은 저장소 관례를 따릅니다.

Codex에서는 `$socrates 일괄 초대 기능을 추가해줘. 코딩 전에 원하는 동작부터 맞추자`, Claude Code에서는 `/socrates`로 호출합니다. 중요한 해석 차이가 생길 수 있는 기능 요청에도 자동으로 선택될 수 있습니다. 이미 명확하고 승인된 일반 수정에는 추가 확인 절차를 붙이지 않습니다.

구현 전에는 목표·범위·실제 동작·관련 예외·유지할 기존 동작·완료 조건을 간결하게 확인합니다. 결과를 바꾸는 미결정 사항이 남아 있으면 정렬됐다고 선언하지 않습니다. 객체 책임은 클래스, 모듈 경계는 컴포넌트, 호출 순서와 실패는 시퀀스, 데이터 변환과 저장은 데이터 흐름도, 수명주기는 상태도, 조건 분기는 플로우차트로 확인합니다. 현재 동작과 제안을 구분하고 중요한 실패 경로를 포함합니다. 단순한 변경은 그림 없이 진행합니다.

정렬 흐름의 최종 확인은 구체적인 요구사항과 설계를 대상으로 합니다. 확인 전에는 자료 조사와 채팅 안의 설계를 진행하되 제품 코드·테스트·의존성·설정은 수정하지 않습니다. 동일한 구체적 범위에 대해 이미 받은 최종 승인은 재사용합니다. 사용자의 명시적인 결정 위임이나 확인 생략 지시는 존중하지만 침묵이나 급하다는 말로 이를 추정하지 않습니다. 확인 후 구현과 검증을 이어가고, 합의한 동작·범위·제약이 달라져야 할 때만 해당 결정을 다시 확인합니다.

학습에서는 사용자가 관계를 이해했는지, 구현에서는 LLM의 해석이 사용자 의도와 맞는지를 확인합니다. 학습 중 퀴즈를 생략해 달라는 말이 제품 정책의 결정 위임을 뜻하지는 않습니다. 스킬만으로 정합성을 보장할 수는 없으므로 실제 결정 과정·도구 호출·완료 조건의 검증 결과를 함께 평가합니다.

[구현 정렬 지침](reference/skill-references/implementation-alignment.md)과 [실제 모델 평가 안내](evals/README.md)를 참고하세요.

[v2.2.1 완료 경계 평가](evals/reports/2026-10-26-v2.2.1.md)

## 학습 동작

버전 2.2.1은 요청된 학습 목표가 이미 완료됐는지 먼저 판단합니다. 맞은 답으로 끝난 목표는 짧게 확인하고 마치되, 별도로 요청한 연습·설명·승인된 수정은 계속합니다. 독립 검토가 없으면 짧은 코드 설명을 결론·실행 흐름·나머지 요청된 사실로 구성하고, 요청 밖의 제안과 근거 없는 보증 문구만 삭제합니다. 답 전체를 다시 쓰지 않습니다.

버전 2.2는 오개념 교정·요청된 연습·요구사항 비교에서 완성된 초안을 검토합니다. 호스트가 에이전트 위임을 지원하면 새로운 읽기 전용 검토자에게 원래 요청, 근거, 그림·표·마지막 질문까지 전달하고 실제 검토 결과를 받은 뒤 필요한 부분만 수정합니다. 이미 맞는 답으로 목표가 끝났거나 명확한 일반 수정이면 생략합니다. 위임 도구가 없으면 일반적인 근거 중심 작성 흐름을 따르며, 검토자 전용 지침을 읽거나 검토자를 흉내 내지 않습니다. 실행 시간과 비용이 추가될 수 있고, 런타임이 강제하는 차단 장치는 아닙니다.

적용 질문은 설명 전에 준비해 오해한 모델과 올바른 모델의 답이 실제로 갈리는지 확인합니다. 외부 호출과 확정되지 않은 효과, 실패 중단과 롤백, 원자성과 동시 조회의 가시성을 구분합니다. 사용자가 요청한 수정·추가 선택지·쉬운 확인 문제는 유지합니다. 비교 실험, 검토 생략, 실패한 초기 호출, 남은 결함은 보고서에 공개합니다. 과거 [v2.1.2 결과](evals/reports/2026-10-26-v2.1.2.md)는 그대로 보존합니다.

v2.1에서는 [Sphinx](https://github.com/parthh01/sphinx)의 아이디어를 참고해 근거와 질문의 품질을 보완했습니다. 질문 전에 최소 결과·인과관계를 정하고, 사용자를 판단하기 전에 질문 자체를 검증하며, 적용 능력이 중요할 때 조건이 달라진 사례를 사용합니다. 같은 의미의 답을 인정하고 뒤늦게 합격 조건을 추가하지 않습니다. 잘못된 질문은 설명자의 오류로 수정하고, 버그를 이해하는 것과 승인하는 것을 구분합니다. 근거가 바뀌면 영향을 받은 결론만 재확인합니다. 이는 대화 규칙이며 Git 차단이나 완전한 이해의 보증이 아닙니다. 구현 정렬을 사용자 퀴즈로 바꾸지도 않습니다.

답이 어긋나면 다음 내용으로 넘어가지 않습니다. 이해하지 못한 부분만 다른 그림·비유·사례로 다시 설명하고, 사용자의 답에서 핵심 관계가 정확히 드러날 때까지 같은 목표를 이어갑니다.

## 어떻게 동작하는가

```text
요청
  ↓
큰 흐름을 시각화
  ↓
핵심 질문 하나
  ↓
사용자의 답
  ├─ 핵심 관계가 맞음 → 다음 단계 또는 종료
  └─ 틀리거나 부족함 → 해당 부분을 다시 그림 → 같은 목표 재확인
```

여기서 “얼라인됐다”는 모델이 사람의 머릿속을 100% 안다는 뜻이 아닙니다. **현재 학습 목표의 핵심 관계를 사용자가 자기 말로 정확히 설명하거나 새 사례에 적용했다**는 관찰 가능한 기준입니다.

사용자가 질문을 원하지 않거나 답을 바로 달라고 하면 문답을 멈춥니다. 다른 사람에게 보낼 설명 자료를 요청한 경우에도 완성된 자료만 제공합니다.

## 언제 쓰는가

| 원하는 결과 | 요청 예시 | Socrates의 동작 |
|---|---|---|
| 코딩 의도 정렬 | `$socrates 일괄 초대를 추가해줘. 코딩 전에 동작과 설계부터 맞추자.` | 코드 조사, 중요한 빈칸의 역질문, 설계 교차 확인을 거쳐 최종 확인 후 구현 |
| 처음 보는 개념 이해 | `$socrates 데이터베이스 인덱스를 백엔드 입문자에게 설명해줘.` | 전체 구조를 먼저 그리고 핵심 질문 하나로 이해를 확인 |
| 코드나 모듈 흐름 파악 | `$socrates 이 결제 모듈이 어떻게 동작하는지 코드 근거로 보여줘.` | 실제 코드를 읽고 데이터·제어·실패 경로를 시각화 |
| 기존 시스템에 기능 추가 | `$socrates 주문 서비스에 예약 주문을 넣기 전에 현재 흐름과 연결 지점을 설명해줘.` | 현재 동작과 제안을 구분하고 지켜야 할 규칙과 테스트까지 연결 |
| 트레이드오프 이해 | `$socrates polling과 webhook의 선택 기준을 그림으로 설명해줘.` | 장점과 비용을 같은 인과관계 위에 배치 |
| 장애 원인 이해 | `$socrates 이 타임아웃 장애가 왜 재시도 폭증으로 이어졌는지 보여줘.` | 원인·전파·영향·복구를 타임라인이나 피드백 루프로 표현 |
| 내 이해 점검 | `$socrates 내가 이해한 캐시 갱신 방식은 이래. 틀린 연결을 찾아줘: ...` | 맞는 부분과 어긋난 부분을 나누고 같은 목표를 다시 확인 |
| 다른 사람에게 전달 | `$socrates 이 장애를 매니저에게 보여줄 한 장 설명으로 만들어줘.` | 원래 사용자를 퀴즈 내지 않고 바로 공유할 수 있는 결과물 작성 |

## 일반 응답과 무엇이 다른가

Socrates가 모델을 더 똑똑하게 만드는 것은 아닙니다. 차이는 설명을 매번 같은 학습 흐름으로 이끈다는 점입니다.

| 상황 | 일반 응답 | Socrates |
|---|---|---|
| 설명 시작 | 문단·불릿·표 중 모델이 임의로 선택 | 큰 흐름을 그림으로 먼저 제시 |
| 이해 확인 | 생략하거나 여러 질문을 붙일 수 있음 | 핵심 관계를 확인하는 질문 하나만 제시 |
| 틀린 답 | 정답을 알려준 뒤 다른 주제로 갈 수 있음 | 다음 단계로 넘어가지 않고 해당 부분을 다시 시각화 |
| 코드·장애 설명 | 요약이나 해결책부터 제시할 수 있음 | 현재 흐름과 인과관계를 먼저 보여주고 근거와 제안을 구분 |
| 반복 사용 | 요청할 때마다 형식이 달라질 수 있음 | 시각화 → 질문 → 교정이라는 흐름을 유지 |

일반 모델도 명시적으로 “시각화하고 질문 하나를 해 달라”고 요청하면 좋은 답을 만들 수 있습니다. Socrates의 가치는 정확도 우위가 아니라 이 형식을 매번 다시 적지 않아도 된다는 데 있습니다.

## 어떤 시각화를 만드는가

- Codex나 Claude Code가 아티팩트·시각화 화면을 지원하면 그 기능을 우선 사용합니다.
- ELI5나 그림 설명을 요청하면 큰 다이어그램과 적은 글자로 구성된 자체 완결형 HTML 아티팩트를 우선합니다.
- 해당 기능이 없으면 채팅 안에 흐름도·타임라인·상태도·트리·비교표를 만듭니다.
- 사용자가 파일을 요청하지 않았다면 HTML을 만들기 위해 저장소에 파일을 추가하지 않습니다.
- 코드와 시스템은 먼저 원문을 읽고, 현재 동작·제안·모르는 부분을 시각적으로 구분합니다.

단순한 사실에는 장식용 그림을 붙이지 않습니다. 화살표·색·경계·라벨은 모두 실제 관계를 설명해야 합니다.

## 실제 응답 테스트

편집 가능한 임시 저장소에서 여섯 시나리오를 검증합니다. 이번 버전은 Sonnet 5.5 high로 실행했습니다. 네 턴에 걸친 구현 합의, 모순된 요구사항, 이미 승인된 수정, 학습 오개념 교정, 정답 이후 학습 종료, 질문 생략을 다룹니다. 실제 도구 호출과 파일 변경을 기록하고 구현 후 별도로 준비한 완료 조건을 검증합니다. 실행 명령·모델 선택·격리 범위·의미 검토 기준은 [평가 안내](evals/README.md)에 정리했습니다.

2026-09-09 실행에서는 두 가지 표현 문제를 보완하고 관련 사례를 재실행한 뒤 구현·회귀 검증을 통과했습니다. 근거·수정 이력·검증 범위는 [검증 보고서](evals/reports/2026-09-09.md)에 기록했습니다.

이전 v1.1.0 학습 평가는 2026-08-24에 Codex로 실행한 기록입니다. 현재 모델이나 새 구현 흐름의 검증 결과로 사용하지 않습니다.

## 호출 방법

| 도구 | 명시적 호출 |
|---|---|
| Codex | `$socrates <요청>` |
| Claude Code | `/socrates <요청>` |

설명·학습·ELI5·그림 설명·코드 흐름·트레이드오프·장애 원인·멘탈 모델 점검 요청에도 자동으로 선택될 수 있습니다. 이미 명확한 일반 코드 수정이나 짧은 문장 편집을 학습이나 추가 승인 절차로 바꾸지 않습니다.

## 설치

Node.js 22 이상과 Codex 또는 Claude Code가 필요합니다.

현재 사용자에게 Codex와 Claude Code용 스킬을 함께 설치:

```bash
node scripts/install.mjs --mode install --platform both --scope global --source-root "$PWD"
```

<details>
<summary>한쪽만 설치하거나 특정 저장소에 설치·삭제하기</summary>

```bash
# Codex만 설치
node scripts/install.mjs --mode install --platform codex --scope global --source-root "$PWD"

# Claude Code만 설치
node scripts/install.mjs --mode install --platform claude --scope global --source-root "$PWD"

# 특정 저장소에 둘 다 설치
node scripts/install.mjs --mode install --platform both --scope repo --target-repo /absolute/path/to/repo --source-root "$PWD"

# 현재 사용자 범위에서 둘 다 삭제
node scripts/install.mjs --mode uninstall --platform both --scope global --source-root "$PWD"
```

| 도구 | 사용자 범위 | 저장소 범위 |
|---|---|---|
| Codex | `$HOME/.agents/skills/socrates` | `.agents/skills/socrates` |
| Claude Code | `$HOME/.claude/skills/socrates` | `.claude/skills/socrates` |

사용자 지정 `CODEX_HOME`이 있거나 기존 Codex 스킬 복사본이 발견되면 호환성을 위해 `$CODEX_HOME/skills/socrates`도 함께 관리합니다.

</details>

### 기존 버전에서 업데이트

저장소를 최신 상태로 받은 뒤 설치 명령을 다시 실행하면 관리 중인 스킬이 v2.2.1으로 교체됩니다. 릴리스 태그를 발행하기 전에도 로컬 원본 설치 명령을 사용할 수 있습니다.

v0.10.0을 사용했다면 이전 설치를 먼저 제거합니다.

```bash
curl -fsSL https://raw.githubusercontent.com/jiyeongjun/socrates-protocol/v0.10.0/scripts/install.mjs \
  | SOCRATES_INSTALL_RUN=1 node --input-type=module - --mode uninstall --platform both --scope global --version v0.10.0

node scripts/install.mjs --mode install --platform both --scope global --source-root "$PWD"
```

설치 스크립트는 설치 주체를 확인할 수 없거나 사용자가 수정한 기존 폴더를 강제로 지우지 않습니다.

## 개발 및 검증

하나의 원본에서 Codex와 Claude Code용 패키지를 생성합니다.

```text
reference/skill-body.md
reference/skill-references/
        │
        ├── .agents/skills/socrates/   # Codex
        └── .claude/skills/socrates/   # Claude Code
```

```bash
npm run build:skills
npm run verify:skills
npm run verify:release-assets
npm run test:evals
npm test
```

평가 세트에는 설명, 시각화, 대화형 학습, 독자에 맞춘 설명, 일반 작업 비개입, 패키징을 다루는 테스트 사례 23개와 자동 판정 45개가 있습니다.

구현 정렬과 학습 회귀는 편집 가능한 별도 평가로 두 호스트에서 확인합니다. 다음 명령은 최신 CLI와 해당 계정 인증을 사용해 실제 모델을 호출합니다.

```bash
SOCRATES_LIVE_EVAL=1 SOCRATES_ALIGNMENT_HOST=codex npm run eval:alignment
SOCRATES_LIVE_EVAL=1 SOCRATES_ALIGNMENT_HOST=claude npm run eval:alignment
```

## 참고한 원본

Socrates의 시각화 우선 방향은 공개된 Claude Community ELI5 플러그인을 참고했습니다. 원본은 큰 그림과 적은 글자의 HTML 아티팩트에 집중하며, Socrates는 여기에 질문 기반 얼라인먼트, 틀린 답 교정, 코드 근거 확인을 더합니다.

- [Claude Community ELI5 공개 코드](https://github.com/anthropics/claude-plugins-community/tree/main/eli5)

## 라이선스

MIT
