# Portfolio verification / 検証範囲

**Service ended / サービス終了**

The records below describe earlier reviews and tests. The bot is no longer available in chat. AWS resource status has not been rechecked.

以下は開発当時の記録です。端末の再起動、通信復旧、24時間の連続稼働は未検証です。

Review date: 2026-09-08. Tracking: [Issue #10](https://github.com/ekseh93/kakao-maple-bot/issues/10).

## Source and evidence

| Layer                       | Evidence                                                                                                           | Meaning                                                                                     |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| Reviewed baseline           | [PR #9](https://github.com/ekseh93/kakao-maple-bot/pull/9), main commit `c57eb1415cae9e30768ff359e9de482b5ee8a82f` | Previously reviewed and merged source                                                       |
| Follow-up snapshot          | `d77fbd785a4181fce6b9ceb5bf3a2563756563eb`, 13 commits ahead of the baseline                                       | Existing work imported as a snapshot; its private literals are removed before integration   |
| Reproduced failure          | [CI run 34077121100](https://github.com/ekseh93/kakao-maple-bot/actions/runs/34077121100)                          | Formatting failed; later tests/build were skipped in that run                               |
| Local regression checks     | 196 Vitest tests: core 68, providers 56, Lambda 72                                                                 | Includes private-configuration default-deny and optional air-quality body/error regressions |
| Remote checks               | Follow the PR linked from Issue #10 and its Checks tab                                                             | Only a completed successful run for the reviewed revision is a pass                         |
| Historical AWS observations | [Change log](14-change-log.md)                                                                                     | Prior deployment records, not fresh observations during this review                         |
| Device                      | [E2E checklist](16-phone-e2e-checklist.md), [Issue #7](https://github.com/ekseh93/kakao-maple-bot/issues/7)        | Use is user-confirmed; independent recovery/24-hour checks remain open                      |

The test count is a dated local observation, not a permanent badge or a production success-rate measurement. CI logs are the revision-specific source for later test totals.

### Observed delivery checks

- [PR #11](https://github.com/ekseh93/kakao-maple-bot/pull/11) integrates the snapshot. Revision `a365f2a32650f0dd201fda2c7d2f66a6fc2c2af8` passed all suites and `verify` in [PR CI run 34214463752](https://github.com/ekseh93/kakao-maple-bot/actions/runs/34214463752).
- Local formatting, lint, typecheck, policy check, secret scan, 4 secret-scanner tests, audit, relay/adapter syntax, and Lambda bundling passed. Terraform backend-free initialization and `terraform validate` passed without AWS credentials.
- Relative file links were checked in the edited Markdown files. This check does not validate external URLs or heading anchors.
- The active `main-requires-pull-request` ruleset (ID 22531401) was queried after its update: PR required, zero approving reviews, conversation resolution required, strict required `verify` (GitHub Actions integration 15368), no bypass actors. Existing branch protection also retains required `verify` and prohibits force pushes/deletion.
- CodeRabbit initially reported a skipped review, which is not a completed review despite a green status. Manual review was requested using its supported controls; the PR review timeline is authoritative.
- Its focused review questioned the visibility of the merge gate. The [evidence-backed response](https://github.com/ekseh93/kakao-maple-bot/pull/11#issuecomment-5583635198) distinguishes the pre-existing branch protection from the new ruleset and records the explicit gate added to the ruleset. An advisory comment is not a formal approval.
- Issues #1 and #3 were closed on code-level evidence. Obsolete scopes #2 and #6 were closed as not planned. Acceptance audits #4/#5 and device reliability #7 remain open with explicit limits.
- GitHub Projects could not be inspected because the current token lacks `read:project`. No board or additional permission was created.

## Integration choices

- Start a new branch from main, import the follow-up snapshot, then sanitize and review the resulting files. Existing branches are not rewritten.
- Preserve the optional private command through `PRIVATE_COMMAND_SENDER` and `PRIVATE_COMMAND_REPLY`. Empty configuration returns no reply.
- Supply these values privately during a separately approved deployment. Terraform exposes sensitive variables `private_command_sender` and `private_command_reply`; this review does not populate them or update production.
- Private display-name matching is not strong identity authentication.
- Existing public branch history may still contain prior identity/content literals. Sanitizing the new snapshot does not remove them from that history. History rewriting and credential rotation are separate operations.
- The CloudFormation deployment helper is a legacy alternative and needs parameter reconciliation before use; the integration does not certify both deployment paths.

## 検証の読み方

「テスト成功」「AWSでの確認」「端末での利用確認」は別の証拠です。今回の文書・CI改善で本番へデプロイしたとは説明しません。AI支援によるコード生成と、要件判断・レビュー・実行した検証も区別します。

画像は編集された説明資料、匿名統計のsample JSONは仮想データです。画像やsampleの数値を稼働実績として引用しません。キャッシュは実行環境内のメモリであり、分散キャッシュの実績を示すものではありません。

## Items left open at service end

1. Finish device recovery and bounded-duration reliability checks in Issue #7.
2. Measure latency/error ratios with anonymized logs before reporting performance improvements.
3. Add a credential-free Japanese fixture demo if recruiter access remains a practical obstacle.
4. Reconcile deployment tooling and record approved releases with source revision and smoke-test results.

These were proposed follow-ups. No further deployment or device test is scheduled here.
