# Kakao Maple Bot

[한국어](README.ko.md) · [English](README.en.md)

> **このボットの運用は終了しました。** 開発時の画面やコード、[開発の振り返り](docs/25-retrospective.ja.md)を公開しています。

友人とゲームをしていると、キャラクターの情報を調べたり、報酬を分けたりするたびに、複数のサイトを開く必要がありました。そこで、カカオトークのグループチャットで情報を検索したり、報酬を計算したりできるボットを作りました。

## 使い方の例

「手数料を引くと、1人いくら？」というときは、金額・人数・手数料率をまとめて入力します。

| チャットへの入力例 | `!계산기 25.3억 2명 5퍼` |
| --- | --- |
| 計算内容 | ゲーム内通貨の25億3,000万メルから手数料5%を引き、残りを2人で分けます。 |
| 計算結果 | 手数料は126,500,000メル。**1人あたり1,201,750,000メル** |

[計算例のテスト](tests/core.test.ts#L268-L270) · [利用画面のイメージ（日本語訳）](docs/assets/kakao-bot-evidence-ja.png)

## 私が担当したこととAIの使い方

- **機能を考える**　利用者の意見を聞き、どんな情報を、どのような形で返すと便利かを整理しました。
- **コードを作る**　必要な機能をChatGPTとOpenAI Codexに伝え、コードの大部分を生成AIに作成してもらいました。
- **動きを確かめる**　入力から返信までの流れを確認しました。期待した結果と違うときは、入力例と問題点をAIに伝え、修正後にもう一度テストしました。

## 作ってみて気づいたこと

以前は、利用者が指定できる範囲を超えた数字を入力しても、「使い方を確認してください」としか表示されませんでした。これではどこを直せばよいか分かりにくいため、返信に「280〜299」のような範囲と、すぐに試せる入力例を加えました。

[開発の振り返りを読む](docs/25-retrospective.ja.md)　最初に作る機能の選び方や、AIへの依頼、ブランチの分け方、実機での確認についてまとめました。

## 改善例　気温と湿度だけでも伝える

天気を調べるときは、気温・湿度と大気質の情報を別々のAPIから取得します。大気質の情報だけが遅れても、気温と湿度を伝えられるように、待ち時間を1.2秒に制限しました。応答が遅い場合やデータの形式が正しくない場合の動作は、テスト用のデータで確認しました。

[技術事例3件](docs/22-engineering-case-studies.ja.md) · [テストコード](tests/providers.test.ts) · [検証記録](docs/23-portfolio-verification.md)

<details>
<summary>技術構成・実装の根拠・ローカルでの検証手順</summary>

`TypeScript` · `AWS Lambda` · `API Gateway` · `DynamoDB` · `Terraform` · `Vitest` · `GitHub Actions`

## 構成

```mermaid
flowchart TD
    User["KakaoTalk / Android通知"] --> Relay["MessengerBot R · HTTPS中継"]
    Relay --> Gateway["API Gateway HTTP API"]
    Gateway --> Lambda["Lambda · 認証 / 入力検証 / 振り分け"]
    Lambda --> Core["計算 / 応答整形"]
    Lambda --> Providers["外部APIアダプター"]
    Providers --> APIs["Nexon / Open-Meteoなど"]
    Lambda --> Memory["実行環境内のキャッシュ / 重複判定"]
    Lambda --> DynamoDB["DynamoDB · 匿名の累積件数"]
```

Android端末を中継処理に限定し、業務ロジックをHTTP APIの先に分離しています。別のメッセンジャーへの移植は未検証ですが、計算や外部API処理は端末なしでテストできます。

- 外部サービスのAPIキーはバックエンドで管理します。端末にはバックエンド認証用の共有シークレットだけを設定し、Gitには保存しません。
- キャッシュ、重複判定、アクセス頻度制限はLambda実行環境内のメモリを使用します。再起動後の保持や複数インスタンス間の共有は保証しません。
- DynamoDBには匿名の累積件数と更新時刻を保存します。会話本文や利用者名を保存する仕組みではありません。

[詳細設計](docs/03-architecture.md) · [設計判断の記録](docs/decisions/README.md)

[匿名統計の運用観測ランブック](docs/24-observability-runbook.md)

## 技術的な判断と根拠

| 課題                                   | 判断                                                     | 確認できる資料                                                                                          |
| -------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 大気質APIの障害で天気全体が返せない    | 大気質を任意項目にし、本文取得まで1.2秒で制限する        | [実装](packages/providers/src/index.ts)・[回帰テスト](tests/providers.test.ts)                          |
| 利用者の計算式を安全に処理したい       | コード評価を使わず、字句解析と再帰下降構文解析で計算する | [計算機](packages/core/src/calculator.ts)                                                               |
| 秘密情報の検査が安全な例示まで検出する | 例示値と設定参照を区別し、検出値そのものはログに出さない | [検査コード](scripts/secret-check-core.mjs)・[PR #9](https://github.com/ekseh93/kakao-maple-bot/pull/9) |
| 長い結果がスマートフォンで読みにくい   | 装備情報は保持し、端末側でメッセージを分割する           | [中継スクリプト](apps/phone-relay/bot.js)                                                               |

## 変更管理とレビュー

`Issue → 作業ブランチ → PR → CI / CodeRabbit → 指摘の検討・修正 → main`

品質、セキュリティ、テスト・ビルドの検査を並列で実行し、すべて成功した場合だけ最終チェックの `verify` を通します。CodeRabbitの日本語レビューは補助として使い、指摘の採用・修正・不採用の理由を記録します。

[PR #9](https://github.com/ekseh93/kakao-maple-bot/pull/9) で検査の不備を修正し、[PR #11](https://github.com/ekseh93/kakao-maple-bot/pull/11) で後続の変更を統合しました。

[運用ルール](docs/21-development-workflow.md) · [障害記録](docs/13-troubleshooting.md) · [変更履歴](docs/14-change-log.md)

## 利用と検証

友人とのグループチャットで利用していました。端末の再起動後や通信が切れた後の動作、24時間の連続稼働については、検証を完了していません。

<img src="docs/assets/kakao-bot-evidence-ja.png" width="320" alt="個人情報を除き、日本語に翻訳・簡略化した利用説明画像" />

画像は編集・翻訳した説明資料です。実際のAPI出力を証明する一次資料ではありません。[画像の扱い](docs/17-portfolio-evidence.md)

テスト結果は対象版と一緒に[検証記録](docs/23-portfolio-verification.md)へ記載します。リポジトリの検査、過去のAWS確認、利用者の端末確認を区別し、未測定の応答速度や稼働率を実績として表示しません。PRのマージと本番へのデプロイも別の作業です。

## 代表的な機能

| 用途           | コマンド例                                     | 技術的な観点                           |
| -------------- | ---------------------------------------------- | -------------------------------------- |
| ゲーム情報     | `!정보 キャラクター名`、`!장비 キャラクター名` | 公式API、応答検証、数値集計            |
| 計算           | `!계산기 25.3억 2명 5퍼`                       | 単位、手数料、均等分配の処理           |
| 生活情報       | `!날씨 도쿄`、`!환율`                          | キャッシュ、時間制限、部分失敗         |
| お知らせ・抽選 | `!썬데이`、`!시드링`                           | 重複通知の制御、確率表の解釈           |
| PC情報         | `!다나와견적`                                  | 認証済みアダプターと外部プロセスの分離 |
| 運用           | `!통계`、`!상태`                               | 管理者制限、匿名集計                   |

全コマンドは[コマンド仕様](docs/04-command-specification.md)にあります。開発・運用資料の一部は韓国語です。

## 手元での検証

Node.js 22、pnpm 11.19.0を使用します。実APIキーなしで固定データを使ったテストを実行できます。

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

[設定項目](.env.example) · [Terraform運用](infra/terraform/README.md) · [テスト方針](docs/07-test-strategy.md)

## 制約

- 個人・非商用プロジェクトです。一般アカウントの中継は公式Kakaoチャットボット連携ではなく、アカウントや端末の制約を受けます。
- 無料枠は請求額0円を保証しません。商用SLAや分散環境での重複排除を保証するものではありません。
- 公開HTMLを扱う機能は構造変更・アクセス制限で失敗します。Maple.GGとMaplescouterはリンク表示のみです。
- 株価は参照専用で、売買や利益保証は行いません。
- ライセンスは付与していません。公開は再配布・商用利用の許諾を意味しません。

[匿名統計の合成サンプルを表示](docs/assets/command-usage-sample.svg) · [ 集計方法（サンプルは架空のデータです） ](docs/portfolio/command-usage.md)

[![checks](https://github.com/ekseh93/kakao-maple-bot/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/ekseh93/kakao-maple-bot/actions/workflows/checks.yml)

</details>
