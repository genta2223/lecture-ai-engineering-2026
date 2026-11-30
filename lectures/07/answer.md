# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::386776109033:role/aie2026-shared-bedrock-invoke"
            }
        }
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2ET4J1VR5PP8V`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text

```

- 気づき・疑問：Terraform の `plan` で作成リソース数（36件）や公開範囲・IAM 権限（`bedrock:InvokeModel` 等）を事前に確認したうえで `apply` することで、安全にデプロイできることを実感した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1
- やったこと：Terraform と AWS CLI をローカル環境（Windows）に導入し、state 用 S3 バケットの作成・フロントエンドビルド・`simplechat` の初回デプロイ（基礎）、`temperature` 変更による再デプロイ（実装）、Secrets Manager と `urllib.request` を用いた Gemini API への接続先変更（発展1）までを実施した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作・公開範囲・構成**：CloudFront + S3（OAC 経由で配信、S3 直接アクセス不可）、Cognito User Pool（セルフサインアップ無効、`allowed_emails` のみログイン可）、API Gateway（Cognito Authorizer 付き）+ Lambda（Python 3.14）+ Amazon Bedrock（`us.amazon.nova-lite-v1:0`）の構成でデプロイ。ブラウザから初回ログイン・パスワード変更後、「クラウドとオンプレミスの違いを1行で教えてください。」に対して正常に応答が返ることを確認した（応答：「クラウドはインターネット上でリモートサーバーを利用するサービスであり、オンプレミスは企業内のサーバーを利用する環境の違いです。」）。
  - **月額試算（推論費用）**：Amazon Nova Lite（入力 $0.06 / 出力 $0.24 per 1M tokens）で月間 1,000 回（入力 500 tokens・出力 300 tokens/回）利用した場合、入力 `0.5M × $0.06 = $0.03`、出力 `0.3M × $0.24 = $0.072`、合計 **約 $0.102 / 月（約15円）** と試算。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - **AI ツールを使った箇所**：`simplechat/lambda/index.py` および `simplechat/terraform/lambda.tf` のコード編集、Terraform コマンド案の作成。
  - **自分で確かめた範囲**：`terraform plan` の差分確認、`terraform apply` の承認、ブラウザからの初回ログイン・パスワード変更、および「基礎」「実装」「発展1」の全3パターンでの同一質問に対する応答確認。
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `inferenceConfig.temperature` を `0.7` から `0.2` に変更した（より決定的で安定した応答になるか比較するため）。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`（`aws_lambda_function.chat` の `source_code_hash` と `last_modified` のみ `update in-place`）。
- 変更の前後の結果（同じ質問での違い）：
  - 変更前（`temperature: 0.7`）：「クラウドはインターネット上でリモートサーバーを利用するサービスであり、オンプレミスは企業内のサーバーを利用する環境の違いです。」
  - 変更後（`temperature: 0.2`）：「クラウドはインターネットを通じてリモートサーバー上でサービスを提供するのに対し、オンプレミスは企業の内部ネットワークやサーバーでサービスを提供する点が主な違いです。」
- 戻し方と、戻した結果：発展1へ進む前に、`git restore` で変更を戻し、`terraform plan` / `apply` で元の状態に戻せることを確認した。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Google Gemini API（`gemini-3.5-flash-lite`）
- API の仕様（認証・リクエストとレスポンスの形）：
  - エンドポイント：`POST https://generativelanguage.googleapis.com/v1beta/models/<MODEL_ID>:generateContent`
  - 認証：HTTP ヘッダー `x-goog-api-key` に API キーを指定
  - リクエスト：`contents`（会話履歴の `assistant` を `model` に変換、`parts: [{"text": ...}]`）および `generationConfig`（`maxOutputTokens`, `temperature`, `topP`）
  - レスポンス：`candidates[0].content.parts[0].text` から応答テキスト、`usageMetadata` からトークン数を取得
- API キーの渡し方：Terraform の state に平文で残さないため、AWS CLI で AWS Secrets Manager（`simplechat/gemini-api-key`）に保存し、`lambda.tf` で `data "aws_secretsmanager_secret"` と `secretsmanager:GetSecretValue` 権限・環境変数 `GEMINI_API_KEY_SECRET_ARN` を設定。`index.py` 内で `boto3.client("secretsmanager").get_secret_value` により取得してグローバル変数にキャッシュした。
- 観測した失敗と、その原因・修正の根拠：なし（`terraform plan` で `Plan: 1 to add, 1 to change, 0 to destroy.` を確認後に `apply` し、初回から正常動作）。
- 動作の結果（Lambda のログなど）：ブラウザから同じ質問（「クラウドとオンプレミスの違いを1行で教えてください。」）を送信し、正常に応答が返ることを確認した（応答：「クラウドは「自社でサーバーを持たずネット経由で利用する形態」、オンプレミスは「自社でサーバーを購入し社内で保有・管理する形態」です。」）。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：PR 作成後すぐ実施）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
