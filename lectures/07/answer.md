# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
`  + website_bucket_name        = (known after apply)`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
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

- STEP 4 の apply の最後の行：
`website_bucket_name = "simplechat-web-8a436d12d4711e367e939da59b"`
- STEP 4 の `cloudfront_distribution_id`：
`E1XY549BLZEN58`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T07:14:32.271000+00:00 2026/12/07/[$LATEST]5cac57fc1166436e89a22344ee3a7a8f Using model: us.amazon.nova-lite-v1:0
2026-12-07T07:14:33.134000+00:00 2026/12/07/[$LATEST]5cac57fc1166436e89a22344ee3a7a8f Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問があれば遠慮なく聞いてくださいね。楽しい時間を過ごしましょう！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 32, "totalTokens": 34, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T07:14:33.153000+00:00 2026/12/07/[$LATEST]5cac57fc1166436e89a22344ee3a7a8f REPORT RequestId: acb41b83-abc2-4820-be0d-da6147d2f59a    Duration: 2692.09 ms  Billed Duration: 3050 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 357.32 ms
```

- 気づき・疑問：Terraformに全部任せなのでイメージがわかなかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
```
1. 動作
時刻: 2026-12-07T07:14:33.134000+00:00
使ったモデル: us.amazon.nova-lite-v1:0
トークン数: 34
実行時間: 3050 ms
2. 公開範囲
URL: https://d16ilgs8dx8knp.cloudfront.net/ 誰でもアクセス可能
API: Webで得る手段がないため誰もアクセスできない。
サインアップ: Webに手段がないため自分以外は作れない。
ログインしないと: ずっとログイン画面のままで止まる。
3. 構成
画面の配信: aws_cloudfront_distribution.website、aws_cloudfront_origin_access_control.website
画面ファイルの保存: aws_s3_bucket.website（とその公開ブロック・バケットポリシー・CORS の設定）、aws_s3_object.frontend・index_html・config_js
認証: aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed[0]
APIの入り口: aws_api_gateway_rest_api.chatbot、resource.chat、authorizer.cognito、method.chat_post、integration.chat_post、deployment・stage.prod、OPTIONS用の各リソース、gateway_response.cors
アプリの処理: aws_lambda_function.chat、aws_iam_role.chat_lambda、aws_lambda_permission.api_gateway
回答の生成: Bedrock 専用のリソースはありません。aws_iam_role_policy.chat_lambda_bedrock（呼び出す権限）と、Lambda の環境変数 MODEL_ID だけです
ログ: aws_cloudwatch_log_group.chat_lambda
4. 月額試算
4.1. 1 か月の質問数を仮定します（例：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回）
20000回とする。
4.2. 1 回あたりの入力・出力のトークン数を、STEP 5 のログの `usage` で確かめます（会話を続けると、それまでの会話も入力に含まれます）
"inputTokens": 71, "outputTokens": 512
（アウトプットが512なのは呼び出し側で何か制限をしていると思われる）
4.3. 使ったモデル（`terraform output model_id`）の入力・出力の単価を、[Amazon Bedrock の料金ページ](https://aws.amazon.com/bedrock/pricing/) で調べます
入力：$0.00006 / 1K トークン（$0.06 / 100 万トークン）
出力：$0.00024 / 1K トークン（$0.24 / 100 万トークン）
4.4. 推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）で計算します 
71 × $0.00000006 ＋ 512 × $0.00000024 = $0.00000426 ＋ $0.00012288 ≈ $0.000127
20,000 × $0.00012714 ≈ $2.54
```
- AI ツールを使った箇所と、自分で確かめた範囲：
4.3の単価、4.4の試算はClaude Code、それ以外は全て自分による。
- 気づき・疑問：構成管理はちゃんとドキュメントにしておかないと面倒臭いように思う。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：基礎で出力トークンが512に制限されていたため、simplechat/lambda/index.pyのmaxTokens(195行)を512から2048に変えた。
- plan の差分（最後の行と、変わるリソース）：
最後の行: `Plan: 0 to add, 1 to change, 0 to destroy.`
変わるリソース: 
```
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-07T07:09:41.236+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "NU7ABxeX1X/J/fjPnPFqkhVUtE8xb5JXWf4SWC1effo="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }
```
- 変更の前後の結果（同じ質問での違い）：
世界史に関する質問で、生成途中で止まっていたのがトークンを超える2ターンの質問にも対応できた。
"inputTokens": 614, "outputTokens": 506, "totalTokens": 1120
- 戻し方と、戻した結果：
戻し方
```
terraform plan -out=day7.tfplan
terraform apply day7.tfplan
```
戻した結果: 生成が512トークンで途中で切れた。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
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

- 片付けの状況：済（予定の時期：7日17時）
- `terraform destroy` の最後の行：
`Releasing state lock. This may take a few moments...`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
`バケット simplechat-tfstate-<ACCOUND_ID>-us-east-1 を削除しました。`
