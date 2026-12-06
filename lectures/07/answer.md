# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：EMD3PVHJIG1HC
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T19:26:24.132000+00:00 2026/12/06/[$LATEST]2d96d81bcb2e4d66b57c53197687c8f1 Using model: us.amazon.nova-lite-v1:0
2026-12-06T19:26:26.350000+00:00 2026/12/06/[$LATEST]2d96d81bcb2e4d66b57c53197687c8f1 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！LLM（Large Language Model）について説明しますね。\n\nLLMとは、大規模言語モデルのことです。これは、自然言語処理の分野で、大量のテキストデータを学習して、自然言語を理解し生成する能力を持つ人工知能モデルのことです。具体的には、以下のような特徴があります：\n\n1. **大規模な学習データ**：膨大な量のテキストデータ（例：書籍、ウェブサイト、論文など）を使用して学習されます。\n\n2. **自然言語の理解**：文脈を理解し、自然な会話を生成することができます。これにより、質問応答システムやチャットボットとして利用されることがあります。\n\n3. **多様な用途**：翻訳、要約、文章生成、感情分析など、様々な自然言語処理タスクに応用できます。\n\n4. **継続的な学習**：新しいデータを学習することで、知識や能力を継続的に拡張することができます。\n\n主な例として、OpenAIのGPTシリーズ（例：GPT-3、GPT-4）やGoogleのBERT、T5などがあります。これらのモデルは、幅広い分野で応用され、多くのアプリケーションで活用されています。\n\nLLMは、非常に強力なツールですが、同時に誤った情報の生成やバイアスの問題にも注意が必要です。適切な使用と監視が重要です。\n\n他に聞いてみたいことがあれば、教えてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 48, "outputTokens": 330, "totalTokens": 378, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T19:26:26.369000+00:00 2026/12/06/[$LATEST]2d96d81bcb2e4d66b57c53197687c8f1 REPORT RequestId: 4512cf64-9738-4c19-aa29-94ccaba79ef5    Duration: 2237.68 ms    Billed Duration: 2238 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：Terraform の `plan` で作成されるリソース数や IAM の許可権限（Bedrock 呼び出し等）を適用前に確認できるため、安全にクラウド環境を構築できることが分かった。また、Cognito と API Gateway の連携により、未ログインのアクセスが Lambda に届く前に 401 で遮断される仕組みを実測で確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：第7回演習の準備から STEP 5 までを完了させ、自分の AWS アカウントにチャットアプリ（`simplechat`）を Terraform で初回デプロイした。公開 URL からのログイン・チャット応答、未ログイン時の 401 応答、CloudWatch Logs の出力を確認したうえで、動作・公開範囲・構成・推論の月額試算を整理した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作（STEP 5 のログで確認）**
    - 時刻：`2026-12-06T19:26:24Z` 〜 `2026-12-06T19:26:26Z`（UTC）
    - 使ったモデル：`us.amazon.nova-lite-v1:0`
    - トークン数：入力 `48` tokens、出力 `330` tokens、合計 `378` tokens
    - 実行時間・メモリ：実行時間 `2237.68 ms`（課金対象 `2238 ms`）、割当メモリ `128 MB`、最大使用メモリ `90 MB`
  - **公開範囲**
    - 画面の URL（CloudFront）：URL を知っていればブラウザでログイン画面を開ける（そのため URL は外部に公開しない）。画面ファイルを置く S3 バケット自体はパブリックアクセスをすべてブロックしており、CloudFront（OAC）経由でのみ配信される。
    - サインアップ：画面に新規登録（Create Account）のタブがなく（`allow_admin_create_user_only = true`）、利用者自身でのサインアップはできない。`terraform.tfvars` の `allowed_emails` に登録したメールアドレスのみが仮パスワード付きで作成され、ログインできる。
    - API（API Gateway）：Cognito のトークン検証（`COGNITO_USER_POOLS`）が設定されているため、ログインせずに `/chat` を呼ぶと `HTTP/2 401`（Unauthorized）が返り、Lambda は実行されずチャット機能を利用できない。
  - **構成（役割と AWS リソースの対応）**
    - 画面の配信（CDN／CloudFront）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存（S3）：`aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]`
    - 利用者の認証（Cognito）：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口（API Gateway）：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、および CORS 用の `options` / `cors` 関連リソース
    - アプリの処理（Lambda）：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`
    - 回答の生成（Bedrock）：`aws_iam_role_policy.chat_lambda_bedrock`（および `aws_lambda_function.chat` の環境変数 `MODEL_ID`）
    - ログ（CloudWatch Logs）：`aws_cloudwatch_log_group.chat_lambda`
    - （補足）Terraform の state 保存先：スクリプトで別途作成した S3 バケット（`simplechat-tfstate-<ACCOUNT_ID>-us-east-1`）
  - **月額試算（推論の月額と前提）**
    - 前提（質問数）：利用者 100 人 × 1 日 10 回 × 20 日 ＝ **20,000 回／月**
    - 1 回あたりのトークン数（STEP 5 ログの実測値）：入力 `48` tokens、出力 `330` tokens
    - 単価（`us.amazon.nova-lite-v1:0`、米国内・Standard 従量料金、無料枠差引前）：入力 `$0.06`／100万トークン、出力 `$0.24`／100万トークン
    - 計算式：
      - 月間入力トークン：`20,000 × 48 = 960,000` tokens（`0.96M`）→ `0.96 × $0.06 = $0.0576`
      - 月間出力トークン：`20,000 × 330 = 6,600,000` tokens（`6.60M`）→ `6.60 × $0.24 = $1.5840`
      - **推論の月額合計：`$0.0576 + $1.5840 = $1.6416`（約 $1.64／月）**
    - 補足：実際の会話では過去の履歴（`conversationHistory`）も入力に含まれるため、会話が長くなるほど入力トークンと費用は増加する。また、推論費用とは別に Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の利用料が利用量に応じて発生する。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：各ステップのコマンド手順の確認、エラー（実行ディレクトリの誤り）の原因特定、構成整理と月額試算の計算確認および文章の下書き作成に Gemini を利用した。
  - 自分で確かめた範囲：AWS SSO ログイン、S3 state バケット作成、React ビルド、`terraform.tfvars` の編集、`terraform plan` / `apply` の実行と出力確認、公開 URL でのパスワード変更・質問送信、`curl` による 401 確認、CloudWatch Logs の取得、`terraform state list` によるリソース一覧の確認はすべて自分の環境で実行して目視確認した。
- 気づき・疑問：1 回の質問で入力 48 トークン・出力 330 トークンと出力のほうが約 7 倍多く、単価も出力のほうが 4 倍高いため、推論コストの大部分を出力トークンが占めることが試算を通じて実感できた。実運用では出力長の制御（`maxTokens`）や履歴の扱い方がコスト管理上重要だと感じた。

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。