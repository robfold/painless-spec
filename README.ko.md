# Painless Spec

흐릿한 기능 아이디어를 읽히는 기능 명세와 검증 가능한 행동 예시로 바꿉니다.

Painless Spec은 사용자 관점의 기능 설명과 구체적인 예시 중심의 행동 발견을 결합합니다. Joel 원칙, BDD 관행, 자체 안전·검증 확장을 구분합니다. Cucumber 의존성이나 거대한 PRD 체계가 아니라, 가벼운 작성 컨벤션이자 Codex skill입니다.

[English](README.md) | 한국어

## 구현 전에 합의가 필요한 팀을 위한 도구

다음과 같은 사람에게 필요합니다.

- **제품 관리자와 창업자** — 거친 아이디어를 개발팀이 산정하고 구현할 수 있는 행동 명세로 바꾸고 싶을 때
- **엔지니어와 코딩 에이전트** — 제품 결정을 추측하는 대신 명확한 범위, 규칙, 예시, 미해결 질문이 필요할 때
- **디자이너와 QA** — 사용자에게 보이는 흐름과 실패 동작을 같은 기준으로 검토하고 검증해야 할 때
- **소규모 팀** — 거대한 PRD 체계나 Cucumber 런타임을 도입하지 않고도 명세의 품질을 높이고 싶을 때

## 무엇을 얻는가

| Feature — 제공 기능 | Advantage — 작동 방식 | Benefit — 얻는 이점 |
|---|---|---|
| 사용자 관점의 기능 명세 | 구현 세부사항보다 사용자가 관찰할 수 있는 행동에 대화를 집중시킵니다 | 코드가 굳어 수정 비용이 커지기 전에 무엇이 일어나야 하는지 합의할 수 있습니다 |
| Story, Rules, Examples, Questions 발견 | 확인된 사실과 빠진 결정·가정을 분리합니다 | 구현이나 QA 도중이 아니라 시작 전에 모호함을 발견할 수 있습니다 |
| 명시적인 범위, 흐름, 예외, 실패 동작 | 흐릿한 요청을 검토 가능한 행동 조각으로 나눕니다 | 숨은 결정을 줄인 상태에서 업무를 추정하고 전달하고 일정에 넣을 수 있습니다 |
| 검증 수준 맵 | 중요한 행동을 그것을 증명하는 가장 가벼운 근거와 연결합니다 | 모든 검사를 E2E 테스트로 만들지 않고도 완료 기준을 알 수 있습니다 |
| 출처 대응표와 방법 경계 | 각 작성 규칙을 Joel, BDD, Painless Spec 확장으로 구분합니다 | 막연한 출처 표기를 믿지 않고 스킬의 판단 근거를 확인할 수 있습니다 |
| 선택적 Given/When/Then을 쓰는 Markdown skill | Cucumber 의존성이나 프레임워크 전환 없이 작동합니다 | 이미 쓰는 도구 그대로 다음 기능 요청부터 시작할 수 있습니다 |

실제 변화를 확인하세요: [모호한 기능 요청](examples/before.md) → [검토 가능한 기능 명세](examples/after.md).

## 해결하는 문제

기능 작업은 중요한 결정을 구현자에게 떠넘기는 모호한 티켓이나, 누구도 검토하기 어려운 거대한 문서에서 시작되곤 합니다. Painless Spec은 어느 쪽이든 입력에 있는 유효한 사실만 추려 사용자에게 보이는 행동을 간결하고 검토 가능한 형태로 정리합니다.

## 작업 흐름

다음 다섯 단계를 따릅니다.

1. **Discover(발견)** — 사실을 보태지 않고 스토리, 규칙, 예시, 미해결 질문을 추출합니다.
2. **Explain(설명)** — 결과와 맥락을 사용자 중심의 쉬운 언어로 적습니다.
3. **Specify(명세)** — 범위, 행동, 규칙, 예시, 예외 상황, 실패 동작을 정의합니다.
4. **Connect(연결)** — 중요한 행동을 적정 수준의 검증과 연결하고 기술 메모를 분리합니다.
5. **Review(검토)** — 출처 정확성, 결정 완결성, 가독성, 개정 표시를 확인합니다.

이 skill은 빠진 사실을 지어내거나, 모순을 조용히 한쪽으로 해석하거나, 너무 큰 묶음을 티켓 하나로 포장하거나, 사용자 행동과 구현 세부사항을 섞는 일을 거부합니다.

## 설치

저장소를 복제하고 skill을 사용자 skills 디렉터리로 복사합니다.

```sh
git clone https://github.com/robfold/painless-spec.git
cd painless-spec
mkdir -p ~/.agents/skills
cp -R skills/write-painless-specs ~/.agents/skills/
```

Codex CLI 또는 IDE에서는 `/skills`를 실행하고, ChatGPT 데스크톱 앱에서는 사이드바의 Skills를 엽니다. `write-painless-specs`가 보이지 않으면 Codex를 재시작한 뒤 다시 확인하세요. 설치에 관한 공식 안내는 [Build skills 문서](https://learn.chatgpt.com/docs/build-skills)를 참고하세요.

## 사용

짧은 요청과 함께 `$write-painless-specs`를 호출합니다.

```text
$write-painless-specs 이 비용 승인 요청을 검토 가능한 기능 명세로 바꿔줘.
```

일부러 모호하게 만든 [변환 전 예시](examples/before.md)와 정리된 [변환 후 예시](examples/after.md)를 비교해 보세요.

Painless Spec은 Cucumber에 의존하지 않으며 특정 CLI, 웹앱, 프레임워크를 요구하지도 않습니다. Given/When/Then은 예시를 위한 선택적 표기일 뿐 런타임 선택이 아닙니다.

## 방법의 출처

스킬에 포함된 [출처 대응표](skills/write-painless-specs/references/source-map.md)는 방법의 경계를 다음과 같이 기록합니다.

- Joel Spolsky: 사용자 관점 기능 명세, 단일 책임자, 시나리오, 비목표, 세부 결정, 살아 있는 개정, 읽히는 문장
- Cucumber BDD: Story, Rules, Examples, Questions, 구체적 행동 예시, 선택적 Given/When/Then
- Painless Spec 확장: 입력 근거 경계, 행동 조각 분리, 고위험 결정 보호, unit/integration/system/manual 검증 맵

이 저장소는 원문을 요약하고 링크합니다. 원문 전문을 저장소에 복제하지 않지만, 소유자가 패키지 밖에 별도 로컬 아카이브를 둘 수 있습니다. 패키지 내용만 보고 별도 아카이브가 없다고 단정하면 안 됩니다. 제품 규칙은 사용자가 제공한 근거에서만 가져옵니다.

방법이나 출처를 바꿀 때는 다음 검증을 실행합니다.

```sh
python3 skills/write-painless-specs/scripts/check_provenance.py --check-links
python3 -m unittest skills/write-painless-specs/tests/test_check_provenance.py
```

일반적인 기능 명세 작성에는 이 명령이나 네트워크 접근이 필요하지 않습니다.

## 참고 자료

- Joel Spolsky, [Painless Functional Specifications, Part 1: Why Bother?](https://www.joelonsoftware.com/2000/10/02/painless-functional-specifications-part-1-why-bother/)
- Joel Spolsky, [Part 2: What's a Spec?](https://www.joelonsoftware.com/2000/10/03/painless-functional-specifications-part-2-whats-a-spec/)
- Joel Spolsky, [Part 3: But... How?](https://www.joelonsoftware.com/2000/10/04/painless-functional-specifications-part-3-but-how/)
- Joel Spolsky, [Part 4: Tips](https://www.joelonsoftware.com/2000/10/15/painless-functional-specifications-part-4-tips/)
- Joel Spolsky, [WhatTimeIsIt.com Functional Specification](https://www.joelonsoftware.com/whattimeisit/)
- Cucumber, [Behavior-Driven Development](https://cucumber.io/docs/bdd/)
- Cucumber, [Example Mapping](https://cucumber.io/docs/bdd/example-mapping/)
- Cucumber, [Writing better Gherkin](https://cucumber.io/docs/bdd/better-gherkin/)
- Cucumber, [Gherkin Reference](https://cucumber.io/docs/gherkin/reference/)

## 라이선스

MIT. Copyright (c) 2026 Rob.
