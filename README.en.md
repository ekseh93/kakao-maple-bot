# Kakao Maple Bot

[日本語](README.ja.md) · [한국어](README.md)

> **Bot service has ended.** This personal portfolio preserves the source code, usage examples and verification records.

When my friends and I played MapleStory, we often left our KakaoTalk group chat to look up character details or split rewards. I built a bot that brought the results back to the same conversation.

## Example

To answer “How much does each player get after fees?”, one message specifies the amount, player count and fee rate.

| Sample input | `!계산기 25.3억 2명 5퍼` |
| --- | --- |
| Request | Split 2,530,000,000 mesos between two players after a 5% fee. |
| Result | Fee of 126,500,000 mesos. **Each player gets 1,201,750,000 mesos.** |

[Calculation test](tests/core.test.ts#L268-L270) · [Edited chat illustration](docs/assets/kakao-bot-evidence-en.png)

## My role and AI assistance

- **Requirements.** I used feedback from the group to decide which inputs and replies would be useful in chat.
- **Implementation.** I used ChatGPT and OpenAI Codex. Generative AI wrote most of the code.
- **Verification.** I traced the path from input to reply. When the result differed from what I expected, I supplied examples and failure details, requested changes and retested.

## What I learned

When a command failed, the bot sometimes replied with just “Check the usage.” I knew which value to fix because I had worked on the command. A first-time user had to guess. I added the accepted range and an example to the reply. Next time, I would watch someone try again using only that message.

Read the retrospective in [Japanese](docs/25-retrospective.ja.md) or [Korean](docs/25-retrospective.ko.md). It covers the first feature I would build, AI-assisted testing, branch scope and phone verification.

## Handling partial failures

A slow air-quality lookup could hold up a weather reply even when temperature and humidity were available. I set a 1.2-second limit on the optional lookup so the bot could still return the main forecast. Tests simulated slow and malformed responses.

[Three engineering cases in Japanese](docs/22-engineering-case-studies.ja.md) · [Provider tests](tests/providers.test.ts) · [Verification records](docs/23-portfolio-verification.md)

<details>
<summary>Architecture, implementation notes and local checks</summary>

`TypeScript` · `AWS Lambda` · `API Gateway` · `DynamoDB` · `Terraform` · `Vitest` · `GitHub Actions`

## Architecture

```mermaid
flowchart TD
    User["KakaoTalk / Android notifications"] --> Relay["MessengerBot R · HTTPS relay"]
    Relay --> Gateway["API Gateway HTTP API"]
    Gateway --> Lambda["Lambda · authentication / validation / routing"]
    Lambda --> Core["Calculations / formatters"]
    Lambda --> Providers["External API adapters"]
    Providers --> APIs["Nexon / Open-Meteo and others"]
    Lambda --> Memory["Execution-local cache / deduplication"]
    Lambda --> DynamoDB["DynamoDB · anonymous total"]
```

- External API keys stay in the backend. The phone still needs a backend-authentication secret, kept outside Git.
- Caches, rate-limit buckets, and event deduplication use Lambda execution-local memory. They are neither durable nor shared across instances.
- DynamoDB retains an anonymous counter and update time, not conversations or user identities.
- Core logic can be tested without a phone. Porting to another messenger has not been verified.

[Architecture details](docs/03-architecture.md) · [ADRs](docs/decisions/README.md)

[Anonymous observability runbook](docs/24-observability-runbook.md)

## Engineering decisions

| Problem                                       | Decision                                                                      | Evidence                                                                                             |
| --------------------------------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Air-quality failures suppress useful weather  | Treat air quality as optional; apply a 1.2-second budget through body parsing | [Provider](packages/providers/src/index.ts), [regressions](tests/providers.test.ts)                  |
| User arithmetic must not execute code         | Dedicated tokenizer and recursive-descent parser                              | [Calculator](packages/core/src/calculator.ts)                                                        |
| Secret scanning rejects safe examples         | Distinguish placeholders/references and redact finding values                 | [Scanner](scripts/secret-check-core.mjs), [PR #9](https://github.com/ekseh93/kakao-maple-bot/pull/9) |
| Long equipment output is unreadable on mobile | Preserve backend results and split messages at the relay                      | [Phone script](apps/phone-relay/bot.js)                                                              |

## Change management

`Issue → short-lived branch → PR → CI / CodeRabbit → reviewed fixes → main`

Quality, security, and test/build checks run independently. The final `verify` gate succeeds only when every suite succeeds. Japanese CodeRabbit reviews are advisory; accepted and rejected findings need reasons.

[PR #9](https://github.com/ekseh93/kakao-maple-bot/pull/9) records review feedback and regression fixes. [PR #11](https://github.com/ekseh93/kakao-maple-bot/pull/11) integrated subsequent changes.

[Workflow](docs/21-development-workflow.md) · [Troubleshooting](docs/13-troubleshooting.md) · [Change log](docs/14-change-log.md)

## Features and evidence

| Area             | Examples                                     | Focus                                        |
| ---------------- | -------------------------------------------- | -------------------------------------------- |
| Character data   | `!정보 nickname`, `!장비 nickname`           | Official API, validation, aggregation        |
| Calculations     | `!계산기 25.3억 2명 5퍼`, `!사우나 nickname` | Units, fees, boundary cases                  |
| Utilities        | `!날씨 도쿄`, `!환율`, `!주유소 서울`        | Caching, timeouts, partial failure           |
| Events and draws | `!썬데이`, `!시드링`, `!부티크`              | Notification state, probability tables       |
| PC lookups       | `!다나와견적`                                | Authenticated adapter/process boundary       |
| Operations       | `!통계`, `!상태`                             | Administrator restrictions, anonymous totals |

[Full command contract](docs/04-command-specification.md)

<img src="docs/assets/kakao-bot-evidence-en.png" width="320" alt="Redacted, translated illustration of bot usage" />

The image is an edited presentation asset, not primary evidence of exact API output. [Publication policy](docs/17-portfolio-evidence.md)

[Verification records](docs/23-portfolio-verification.md) distinguish local checks, historical AWS observations, and user-device confirmation. Performance targets are not measured achievements. Merging a PR does not deploy it; deployment requires separate approval and recorded observations.

## Local checks

Use Node.js 22 and pnpm 11.19.0. Tests use fixtures without real API credentials.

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

[Configuration names](.env.example) · [Terraform guide](infra/terraform/README.md) · [Test strategy](docs/07-test-strategy.md)

## Constraints

- Personal, non-commercial project. The ordinary-account relay is not an official Kakao chatbot integration and depends on device/account behavior.
- Free tiers do not guarantee a zero bill. No commercial SLA or cross-instance deduplication guarantee is claimed.
- Public-HTML providers can fail after structure or access-policy changes. Maple.GG and Maplescouter are link-only.
- Stock features are read-only; no trades or return guarantees.
- No license has been granted. Publication does not grant redistribution or commercial-use rights.

[View the synthetic anonymous-usage chart](docs/assets/command-usage-sample.svg) · [ How the synthetic data was generated ](docs/portfolio/command-usage.md)

[![checks](https://github.com/ekseh93/kakao-maple-bot/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/ekseh93/kakao-maple-bot/actions/workflows/checks.yml)

</details>
