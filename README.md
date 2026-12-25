# Kakao Maple Bot

[日本語・採用担当者向け](README.ja.md) · [English](README.en.md)

> **봇 서비스는 종료했습니다.** 개발 당시의 사용 예시, 소스 코드와 검증 기록을 개인 포트폴리오로 남겼습니다.

친구들과 게임을 할 때 캐릭터 정보를 찾거나 보상을 나누려면 채팅방과 여러 사이트를 오가야 했습니다. 카카오톡 단체 채팅방에 짧은 명령을 보내면 같은 곳에서 검색 결과와 계산값을 확인할 수 있도록 만들었습니다.

## 사용 예시

“수수료를 빼고 한 명당 얼마씩 받지?”라는 질문에 금액, 인원, 수수료율을 한 번에 입력합니다.

| 입력 예시 | `!계산기 25.3억 2명 5퍼` |
| --- | --- |
| 의미 | 게임머니 25억 3,000만 메소에서 수수료 5%를 빼고 두 명이 나눕니다. |
| 계산 결과 | 수수료 126,500,000메소, **1인당 1,201,750,000메소** |

[계산 테스트](tests/core.test.ts#L268-L270) · [개인정보를 가린 사용 예시](docs/assets/kakao-bot-evidence-redacted.png)

## 직접 맡은 일과 AI 활용

- **요구사항**　이용자 의견을 듣고 채팅방에 무엇을 입력하면 어떤 답을 받는 게 편한지 정리했습니다.
- **구현**　ChatGPT와 OpenAI Codex를 활용했습니다. 코드 대부분은 생성형 AI가 작성했습니다.
- **검증과 개선**　입력이 답장으로 이어지는 흐름을 확인했습니다. 예상과 다르게 동작하면 입력 사례와 문제를 AI에 설명해 수정을 요청하고 다시 테스트했습니다.

## 만들면서 느낀 점

처음에는 입력을 잘못하면 “사용법을 확인해 주세요.”라는 답만 보내는 경우가 있었습니다. 만든 저는 정답을 알았지만 처음 쓰는 사람은 어디를 고쳐야 할지 알기 어려웠습니다. 그래서 답장에 입력 범위와 예시를 넣었습니다. 다음에는 처음 쓰는 사람이 그 안내만 보고 다시 시도할 수 있는지까지 확인하고 싶습니다.

[개발 회고 읽기](docs/25-retrospective.ko.md) · [日本語](docs/25-retrospective.ja.md)

## 개선 사례

기온과 습도를 받아도 별도 대기질 API에서 응답이 늦어지면 날씨 전체를 전달하기 어려웠습니다. 대기질 조회는 1.2초까지만 기다리고, 실패해도 확보한 기온과 습도를 답장에 담도록 개선했습니다. 응답 지연과 잘못된 데이터 형식은 고정된 테스트 데이터로 확인했습니다.

[일본어 기술 사례 3건](docs/22-engineering-case-studies.ja.md) · [테스트 코드](tests/providers.test.ts) · [검증 기록](docs/23-portfolio-verification.md)

<details>
<summary>기술 구성과 구현 근거, 로컬 검증 방법 펼치기</summary>

`TypeScript` · `AWS Lambda` · `API Gateway` · `DynamoDB` · `Terraform` · `Vitest` · `GitHub Actions`

## 아키텍처와 경계

```mermaid
flowchart TD
    User["KakaoTalk / Android 알림"] --> Relay["MessengerBot R · HTTPS 릴레이"]
    Relay --> Gateway["API Gateway HTTP API"]
    Gateway --> Lambda["Lambda · 인증 / 입력 검증 / 라우팅"]
    Lambda --> Core["순수 계산 / 응답 포맷"]
    Lambda --> Providers["외부 API 어댑터 / 타임아웃"]
    Providers --> APIs["Nexon · Open-Meteo 등"]
    Lambda --> Memory["실행 환경 내부 메모리 캐시 / 중복 제거"]
    Lambda --> DynamoDB["DynamoDB · 익명 누적 카운터"]
```

- 외부 API 키는 백엔드에 둡니다. 공기계에는 백엔드 인증용 공유 시크릿이 필요하며 Git에 저장하지 않습니다.
- 캐시·속도 제한·중복 제거 상태는 Lambda 실행 환경 내부에 있습니다. 재시작·동시 인스턴스 사이의 공유나 지속성을 보장하지 않습니다.
- DynamoDB에는 누적 숫자와 갱신 시각을 저장합니다. 원문 대화·방 이름·발신자명을 저장하는 데이터베이스가 아닙니다.
- API 계약과 도메인 로직을 분리했지만, 다른 메신저로의 실제 이식은 검증하지 않았습니다.

[상세 아키텍처](docs/03-architecture.md) · [설계 결정 ADR](docs/decisions/README.md)

[익명 통계 운영 관측 런북](docs/24-observability-runbook.md)

## 설명할 수 있는 기술적 판단

| 문제                                        | 선택과 이유                                                        | 근거                                                                                                    |
| ------------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| 외부 조회 한 곳이 실패하면 전체 결과도 실패 | 대기질은 선택 정보로 처리하고 1.2초 안에 본문까지 읽지 못하면 생략 | [공급자 코드](packages/providers/src/index.ts), [회귀 테스트](tests/providers.test.ts)                  |
| 사용자 계산식을 코드로 실행할 위험          | 토크나이저와 재귀 하강 파서로 허용된 산술만 계산                   | [계산기](packages/core/src/calculator.ts), [core 테스트](tests/core.test.ts)                            |
| CI 비밀정보 검사의 오탐                     | placeholder와 설정 참조를 구분하고 오류에는 파일·줄·규칙만 출력    | [검사기](scripts/secret-check-core.mjs), [리뷰 대응](https://github.com/ekseh93/kakao-maple-bot/pull/9) |
| 긴 응답이 모바일에서 잘림                   | 백엔드는 전체 장비 결과를 만들고 릴레이가 메시지를 분할            | [공기계 스크립트](apps/phone-relay/bot.js)                                                              |

## 개발·검증 흐름

`Issue → 짧은 작업 브랜치 → PR → CI / CodeRabbit → 지적 검토·수정 → main`

CI는 품질, 보안, 테스트·빌드를 독립 실행합니다. 세 검사가 모두 성공해야 최종 검사인 `verify`가 통과합니다. CodeRabbit의 리뷰를 검토하고 수정 결과를 PR에 남겼습니다.

- [Issue #8 → PR #9: 실제 리뷰·수정 사례](https://github.com/ekseh93/kakao-maple-bot/pull/9)
- [Issue #10: 후속 변경 통합과 검증 개선](https://github.com/ekseh93/kakao-maple-bot/issues/10)
- [브랜치·리뷰 운영 규칙](docs/21-development-workflow.md)
- [트러블슈팅](docs/13-troubleshooting.md) · [변경 기록](docs/14-change-log.md)

배포는 병합과 별개입니다. 명시적으로 승인된 배포만 수행하고 대상 커밋, 관측 시각, API 결과를 기록합니다. 이 문서 개편으로 AWS나 공기계를 갱신했다고 주장하지 않습니다.

## 대표 기능

| 분류           | 예시                                        | 구현 관점                                |
| -------------- | ------------------------------------------- | ---------------------------------------- |
| 캐릭터·장비    | `!정보 닉네임`, `!장비 닉네임`              | 공식 API, 응답 검증, 잠재 옵션 합산·정렬 |
| 성장·수익 계산 | `!사우나 닉네임`, `!보스수익 검마 하드 2인` | 정적 데이터, API 갱신 시차, 경계값 검증  |
| 일반 계산      | `!계산기 25.3억 2명 5퍼`                    | 단위·수수료·균등 분배                    |
| 생활 정보      | `!날씨 도쿄`, `!환율`, `!주유소 서울`       | 타임아웃, 캐시, 부분 실패                |
| 공지·미니게임  | `!썬데이`, `!시드링`, `!부티크`             | 공지 중복 처리, 공식 확률표 해석         |
| PC 조회        | `!다나와견적`, `!다나와가격비교`            | 별도 인증 어댑터와 외부 프로세스 경계    |
| 운영           | `!통계`, `!상태`                            | 관리자 제한, 익명 집계                   |

전체 입력 계약과 제약은 [명령어 명세](docs/04-command-specification.md)에 있습니다. `!명령어 도움말`과 `!다나와 도움말`로 사용법을 확인할 수 있습니다.

## 사용 화면과 증거

<img src="docs/assets/kakao-bot-evidence-redacted.png" width="320" alt="개인정보를 제거한 봇 사용 흐름 설명 자료" />

이미지는 편집된 설명 자료이며 정확한 API 출력의 1차 증거가 아닙니다. 영문·일문 이미지는 번역·단순화한 자료입니다. [공개 범위](docs/17-portfolio-evidence.md)

테스트 수·성능·배포 상태는 반드시 대상 버전과 함께 읽어야 합니다. 현재 검수의 로컬 결과와 과거 AWS 기록, 사용자 기기 확인을 [검증 기록](docs/23-portfolio-verification.md)에서 구분합니다. p95 성능과 가용성 목표를 측정된 실적으로 표시하지 않습니다.

## 로컬 실행

Node.js 22, pnpm 11.19.0. 실제 API 키 없이 fixture 기반 검증이 가능합니다.

```sh
pnpm install --frozen-lockfile --ignore-scripts
pnpm format:check
pnpm lint
pnpm phone:check
pnpm phone:test
pnpm pc-deals:check
pnpm policy:check
pnpm secret:test
pnpm secret:check
pnpm audit
pnpm typecheck
pnpm test
pnpm lambda:dry-run
```

설정 이름은 [.env.example](.env.example), 인프라는 [Terraform 안내](infra/terraform/README.md)를 참고하세요. 허용 방은 기본적으로 비어 있습니다.

## 문서와 한계

- [요구사항](docs/02-requirements.md) · [보안·운영](docs/06-security-operations.md) · [테스트 전략](docs/07-test-strategy.md)
- [API·데이터 정책](docs/05-api-data-policy.md) · [공기계 E2E 체크리스트](docs/16-phone-e2e-checklist.md)
- 공식 Kakao 챗봇 연동이 아닌 일반 계정 릴레이이므로 계정·알림·단말 환경에 따른 제약이 있습니다.
- 무료 한도는 비용 0원을 보장하지 않습니다. 상용 SLA, 분산 중복 제거, 24시간 안정성 달성을 주장하지 않습니다.
- 외부 HTML 공급자는 구조 변경·접근 제한으로 실패할 수 있습니다. Maple.GG·Maplescouter는 링크 전용입니다.
- 주식은 조회 전용입니다. 거래·수익 보장 기능은 없습니다.
- 별도 라이선스는 부여하지 않았습니다. 개인 비상업 포트폴리오 공개가 재배포·상업 이용 허락을 의미하지 않습니다.

[익명 통계 가상 샘플 시각화](docs/assets/command-usage-sample.svg) · [ 집계 방법과 가상 데이터 설명 ](docs/portfolio/command-usage.md)

[![checks](https://github.com/ekseh93/kakao-maple-bot/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/ekseh93/kakao-maple-bot/actions/workflows/checks.yml)

</details>
