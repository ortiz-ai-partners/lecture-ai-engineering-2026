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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2V15D0649OVNS`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T06:46:14.812000+00:00 2026/12/07/[$LATEST]76f7bdc7eff645ddbe505952dc2083f8 Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:46:16.568000+00:00 2026/12/07/[$LATEST]76f7bdc7eff645ddbe505952dc2083f8 Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-12-07T06:46:17.896000+00:00 2026/12/07/[$LATEST]76f7bdc7eff645ddbe505952dc2083f8 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？何か質問や話したいことがあれば、遠慮なく教えてくださいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 31, "totalTokens": 34, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:46:17.898000+00:00 2026/12/07/[$LATEST]76f7bdc7eff645ddbe505952dc2083f8 REPORT RequestId: 005b3161-4581-4ee8-9e3e-ee306d50a58b  Duration: 4830.44 ms    Billed Duration: 5167 ms        Memory Size: 128 MB        Max Memory Used: 92 MB  Init Duration: 335.87 ms
2026-12-07T06:47:15.991000+00:00 2026/12/07/[$LATEST]76f7bdc7eff645ddbe505952dc2083f8 Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:47:16.941000+00:00 2026/12/07/[$LATEST]76f7bdc7eff645ddbe505952dc2083f8 Bedrock response: {"output": {"message": {"content": [{"text": "そうですね、いい天気だと気分も晴れやかになりますよね！外に出て散歩したり、何か楽しいアクティビティをしたりするのもいいかもしれません。何か特別な計画はありますか？それとも、天気のいい日のおすすめの過ごし方について話したいですか？🌞🌳"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 46, "outputTokens": 75, "totalTokens": 121, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:47:16.943000+00:00 2026/12/07/[$LATEST]76f7bdc7eff645ddbe505952dc2083f8 REPORT RequestId: 193b22d7-0025-4e36-8ca2-95fd88c8cd7e  Duration: 969.55 ms     Billed Duration: 970 ms Memory Size: 128 MB        Max Memory Used: 92 MB
```

- 気づき・疑問：
  - `terraform.tfvars` の `allowed_emails` を1文字打ち間違えており、招待メールが届きませんでした。再送コマンドで `UserNotFoundException` が出たことで気づき、アドレスを直して plan を取り直しました。plan の最後の行は `Plan: 1 to add, 0 to change, 1 to destroy.` で、変わるのが `aws_cognito_user` だけであることを確かめてから apply しました。設定の誤りを、差分を読んでから安全に直せることを体験できました。
  - 誤って同じ plan ファイルで apply を2回実行したところ、`Saved plan is stale` で止まりました。古い計画では二重に適用されない仕組みになっていると分かりました。
  - 画面で測った応答時間は、1回目が6.55秒、2回目が2.15秒でした。ログを見ると、1回目は `Init Duration`（335.87 ms）に加えて、自分のアカウントの Bedrock が使えず共有のロールへ切り替える時間がかかっていました。2回目の Lambda の実行時間は約0.97秒で、画面での体感との差（約1.2秒）は通信や認証の確認にかかる時間だと考えました。
  - 入力トークンが1回目の3から2回目は46に増えており、それまでの会話が毎回入力に含まれることを数字で確かめられました。
  - 疑問1：会話の履歴は何往復まで入力に含められるのか。実測では1往復ごとに約120トークンが積み上がったので、20往復目の入力は約2,300トークン、20往復分の入力の合計は約22,800トークンになる計算です。上限に達する前に、履歴を切る・要約するなどの工夫がどの時点で必要になるのかを知りたいです。
  - 疑問2：履歴が積み上がった状態で高価なモデルに切り替えると、履歴全体が高い単価で課金されるため、費用が急に増えると予想しました。逆に、最初は高性能なモデルで会話の形を作り、その後は廉価なモデルで続けた場合、費用と回答の質の兼ね合いがどうなるのかに興味があります。宿題の実装でモデルを変更する際に、同じ会話を続けて比べてみたいと考えています。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2（2-1・2-2 とも実施）
- やったこと：演習の STEP 1〜5 を行い、Terraform で初回デプロイをして、公開 URL でログイン・質問・ログを確かめました。ログイン前の API 呼び出しが 401 になることも確かめました。実装では、モデルを Nova Lite から Nova Micro に変えて差分を読み、再デプロイして結果を比べたあと、元に戻しました。発展1では、LLM の接続先を Bedrock（Nova）から Gemini API に変え、動作をログで確かめたあと、元に戻しました。発展2-1では、Lambda をエイリアス経由の構成にし、Green（Nova Micro）を 10% だけ流して確かめてから全体を切り替え、切り戻しました。Terraform を通さない切り戻しで、実物とコードのずれも確かめました。発展2-2では、同じ流れを GitHub Copilot のエージェントに行わせ、3 か所で報告を読んで承認しました（わざと回答が途中で切れる Green を出し、切り戻しまで）。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-07 06:46〜06:47（UTC）に2回質問しました。使ったモデルは `us.amazon.nova-lite-v1:0` です。トークン数は、1回目が入力3・出力31、2回目が入力46・出力75でした。Lambda の実行時間は、1回目が4,830.44 ms（Init Duration 335.87 ms）、2回目が969.55 msでした。1回目は共有の Bedrock のロールへ切り替えています。
  - 公開範囲：画面の URL は、知っていれば誰でもログイン画面を表示できます。ログインできるのは `allowed_emails` に書いたアドレスだけで、画面からのサインアップはできません。API は Cognito のトークンが必要で、ログインしないと質問を送っても 401 が返り、Lambda は呼ばれません。
  - 構成：`terraform state list` で確かめた 36 個のリソースを、役割ごとに整理しました（`data.` で始まる 8 行は参照のみで、作成したリソースではありません）。
    - 画面の配信（CloudFront・2個）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存（S3・8個）：`aws_s3_bucket.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend`（2個）
    - 利用者の認証（Cognito・3個）：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口（API Gateway・17個）：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、CORS 用の `options` の method・integration・method_response・integration_response（各2個）、`aws_api_gateway_gateway_response.cors`（2個）
    - アプリの処理（Lambda・2個）：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`
    - 権限（IAM・3個）：`aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock`（Bedrock を呼ぶ許可）、`aws_iam_role_policy_attachment.chat_lambda_basic`
    - ログ（CloudWatch Logs・1個）：`aws_cloudwatch_log_group.chat_lambda`
  - 月額試算：
    - 前提：利用者100人 × 1日10回 × 20日 ＝ 20,000回／月。1回あたり入力46トークン・出力75トークン（2回目の実測値）。単価は Nova Lite で、100万トークンあたり入力 0.06 ドル・出力 0.24 ドル（2026-12-14 に AWS の料金ページで確認。米国東部（バージニア北部）、地理的クロスリージョン推論、Standard Tier）。
    - 計算：20,000 ×（46 × 0.06 ＋ 75 × 0.24）÷ 1,000,000 ＝ 20,000 × 20.76 ÷ 1,000,000 ＝ 約0.42ドル／月
    - 補足：短い挨拶での実測値をもとにした推論費用のみの試算です。会話が続くと履歴の分だけ入力トークンが増えます。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の費用は含めていません。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツール（Claude）を使った箇所：手順とエラーメッセージの意味の確認、ログの読み方の説明、月額試算の計算の確認、この記録の文章の下書き。
  - 自分で確かめた範囲：コマンドの実行、plan と apply の最後の行の確認、画面でのログインと質問、応答時間の計測、`curl` で 401 が返ることの確認、ログの取得。
- 気づき・疑問：
### 実装 の記録
- 変更したところと理由：
  terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 から us.amazon.nova-micro-v1:0 に変えた（1か所）。
  会話の履歴はブラウザが持っているので、同じタブで会話を続けたまま途中でモデルを替えたら、
  費用と回答の質がどう変わるかを確かめたかった。

- plan の差分（最後の行と、変わるリソース）：
  Plan: 0 to add, 1 to change, 0 to destroy.
  変わるのは aws_lambda_function.chat だけ（update in-place）。
  環境変数 MODEL_ID が "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0" になる。
  IAM などほかのリソースは変わらなかった。Outputs の model_id も同じ向きに変わった。

- 変更の前後の結果（同じ質問での違い）：
  質問は「わたしの好きな食べ物を使って、晩ごはんの献立を1つ考えて。理由も一言そえてね。」
  （先に「好きな食べ物はさつまいも」と伝えてある）

  (1) 同じタブで続けたまま、途中でモデルを替えた場合

  | 時刻 | モデル | 内容 | 入力 | 出力 | 応答 |
  |---|---|---|---|---|---|
  | 20:26 | Lite | 好きな食べ物を伝える | 145 | 91 | 5.5秒 |
  | 20:27 | Lite | 献立を頼む | 267 | 375 | 3.02秒 |
  | 20:32 | Micro | 同じ質問（変更後1回目） | 673 | 354 | 3.05秒 |
  | 20:33 | Micro | 同じ質問（2回目） | 1,055 | 496 | — |

  - 変更後の Micro も「さつまいも」を使って答えた。履歴はブラウザが毎回まるごと送っているため。
  - 入力トークンは 145 → 267 → 673 → 1,055 と、1往復ごとに積み上がった
    （前の入力＋前の出力＋今回の質問、でほぼ合う）。
  - Lambda のログでは 20:32:02 に INIT_START があり、環境変数の変更で実行環境が作りなおされていた。
  - Micro は Lite の回答の形（献立→理由→材料→作り方）をそのまま引き継いだ。
    材料に実在しない名前（粉ふり麺）があった。

  (2) 新しいタブで、同じ4通を Micro だけに送った場合

  | | Lite | Micro |
  |---|---|---|
  | 入力の合計（4通） | 461 | 444 |
  | 出力の合計（4通） | 572 | 563 |
  | 献立の回の入力/出力 | 267 / 375 | 266 / 366 |
  | 献立の回の応答 | 3.02秒 | 2.57秒 |

  - トークン数はほぼ同じなので、費用の差は単価の差になる（試算で Micro は Lite の約57%）。
  - (1) では履歴が増える分で安さが見えにくかった
    （Lite 267/375 の回と Micro 1,055/496 の回が、試算でほぼ同じ金額）。
  - こちらの Micro の献立（さつまいもと鶏もも肉のソテー）には、おかしな材料や手順はなかった。
    質の違いは各1回の結果なので、モデルの差とまでは言えない。

- 戻し方と、戻した結果：
  terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 に手で戻した（tfvars は Git に入っていないため）。
  plan は Plan: 0 to add, 1 to change, 0 to destroy.（MODEL_ID が micro -> lite）。
  apply は Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
  そのあとの terraform plan は No changes. Your infrastructure matches the configuration.
### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API（`https://generativelanguage.googleapis.com/v1beta/models/<モデル>:generateContent`）。モデルは `gemini-3.5-flash-lite` で、環境変数 `MODEL_ID`（`terraform.tfvars` の `model_id`）で渡しました。
- API の仕様（認証・リクエストとレスポンスの形）：先に Codespaces から `curl` で 1 リクエストを送り、形を確かめました。
  - 認証：ヘッダー `x-goog-api-key` に API キーを入れます（Bedrock は Lambda の実行ロールで認証）。
  - リクエスト：会話の履歴は `contents`、役割は `user`・`model`、発言の本文は `"parts": [{"text": ...}]`、生成の設定は `generationConfig`（`maxOutputTokens` など）。Bedrock（Nova）では `messages`、`user`・`assistant`、`"content": [{"text": ...}]`、`inferenceConfig` でした。画面とやりとりする履歴の役割は `assistant` のままにし、Gemini に送るときだけ `model` に変えています。
  - レスポンス：回答は `candidates[0].content.parts[0].text`、トークン数は `usageMetadata`（`promptTokenCount`・`candidatesTokenCount`）。Bedrock（Nova）では `output.message.content[0].text` と `usage` でした。`parts` には `thoughtSignature` という項目も入っていたので、`text` だけを取り出すようにしました。
  - HTTP の呼び出しは、標準ライブラリの `urllib.request` で書きました（Lambda には `index.py` だけをアップロードしているため）。
- API キーの渡し方：AWS CLI で Secrets Manager に保存しました（`aws secretsmanager create-secret --name simplechat/gemini-api-key ...`）。Terraform では `data "aws_secretsmanager_secret"` で名前から ARN だけを読み、Lambda の実行ロールにこのシークレットだけを対象にした `secretsmanager:GetSecretValue` の権限を付け、ARN を環境変数 `GEMINI_SECRET_ARN` で渡しました。キーの値は Terraform の変数・state・コード・Git のどこにも入れていません。Lambda では初回だけ読み出し、グローバル変数に入れて使い回します。
- 観測した失敗と、その原因・修正の根拠：
  - わざと間違った API キーで `curl` を送ると、HTTP 400 が返りました。宿題の表では認証の失敗は 401・403 とされており、第7回の演習で API Gateway にログインなしで送ったときは 401 でした。同じ「認証の失敗」でも、接続先によって返る番号が違うと分かりました。番号だけで原因を決めず、エラーの本文まで読む必要があると考え、Lambda では HTTP エラーの番号と本文の先頭をログに書くようにしました（API キーは本文に含まれません）。
  - 再デプロイ後の Lambda では、2 回の質問でエラーは出ませんでした（429 や timeout は観測していません）。
- 動作の結果（Lambda のログなど）：
  - plan と apply：`Apply complete! Resources: 1 added, 1 changed, 0 destroyed.`（追加は Secrets Manager を読む権限、変更は `aws_lambda_function.chat`）。
  - 画面から、演習と同じ 2 つの質問（「こんにちは」「いい天気だね」）を送りました。ログは次のとおりです（`thoughtSignature` の値と回答の本文は省略しています）。

```text
2026-12-14T05:32:40.164000+00:00 Using model: gemini-3.5-flash-lite
2026-12-14T05:32:41.537000+00:00 Gemini response: {"candidates": [{"content": {"parts": [{"text": "こんにちは！何かお手伝いできることはありますか？", "thoughtSignature": "（省略）"}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 2, "candidatesTokenCount": 11, "totalTokenCount": 13, ...}, "modelVersion": "gemini-3.5-flash-lite", ...}
2026-12-14T05:32:41.546000+00:00 REPORT RequestId: 44448700-bbd2-4e51-8f63-02078167a8ea  Duration: 3212.18 ms  Billed Duration: 3560 ms  Memory Size: 128 MB  Max Memory Used: 92 MB  Init Duration: 347.61 ms
2026-12-14T05:32:46.983000+00:00 Using model: gemini-3.5-flash-lite
2026-12-14T05:32:47.496000+00:00 Gemini response: {"candidates": [{"content": {"parts": [{"text": "（省略）", "thoughtSignature": "（省略）"}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 19, "candidatesTokenCount": 42, "totalTokenCount": 61, ...}, "modelVersion": "gemini-3.5-flash-lite", ...}
2026-12-14T05:32:47.498000+00:00 REPORT RequestId: a6446bad-f2d8-41a3-bcc2-7fee9ebb14c3  Duration: 515.82 ms  Billed Duration: 516 ms  Memory Size: 128 MB  Max Memory Used: 92 MB
```

  - 演習（Nova Lite）との比較：Lambda の実行時間は、1 回目が 4,830 ms → 3,212 ms、2 回目が 970 ms → 516 ms でした。演習の 1 回目にあった共有の Bedrock への切り替え（`Switching` の行）は、今回は出ていません。トークン数は、1 回目が入力 2・出力 11、2 回目が入力 19・出力 42 で、2 回目の入力に 1 回目のやりとりが含まれていること（履歴の積み上がり）は、接続先を変えても同じでした。
  - 気づき：1 回目は、開始から `Using model:` の行までに約 1.8 秒かかっていました。Gemini を呼ぶ前の時間なので、使わなくなった Bedrock のクライアントの準備が残っていることが原因として考えられます（確かめてはいません）。接続先を変えたら、使わない準備や権限も外すと、起動が速くなり、権限も小さくできると考えました。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`index.py` と `lambda.tf` を発展1 の前のコミットの内容に戻し（`git restore --source=HEAD~1`）、`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に書き直しました。plan は `Plan: 0 to add, 1 to change, 1 to destroy.`（変更は `aws_lambda_function.chat`、削除は Secrets Manager を読む権限）で、想定どおりだったので apply しました。画面から質問すると回答が返り、ログは `Using model: us.amazon.nova-lite-v1:0` でした。Secrets Manager のシークレットは Terraform の管理外なので残っており、片付けのときに削除します。
- AI ツールを使った箇所と、自分で確かめた範囲：`index.py` と `lambda.tf` の書き換えは、Claude が作ったスクリプトで行いました。`curl` での確認、シークレットの作成、plan の数の確認と apply、画面での質問、ログの取得、元に戻す操作は自分で行いました。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：次の 4 つを、Green を出す前に決めました。(1) Green のエラーが 0 件。(2) 応答時間が Blue の 2 倍を超えない（各バージョンの最初の呼び出しは除く）。(3) 回答が質問に沿っている。(4) Green が 3 件未満なら、もう 30 回呼んでから判断する。
- 2-1 Green の変更：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えました（1 か所）。あわせて `stable_version = "1"`、`canary_weight = 0.1` を加えました。Blue はバージョン 1（Nova Lite）、Green はバージョン 2（Nova Micro）です。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：エイリアス化は `Plan: 3 to add, 3 to change, 2 to destroy.`、カナリアは `Plan: 0 to add, 2 to change, 0 to destroy.`、切り替えは `Plan: 0 to add, 1 to change, 0 to destroy.`、切り戻しは `Plan: 0 to add, 1 to change, 0 to destroy.` でした。どれも、適用する前に手順書の数と一致することを確かめました。エイリアス化のあと、最初のバージョンは `1` でした。
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：エイリアス `live` を 30 回呼び、バージョン 1 が 24 回、バージョン 2 が 6 回でした（10% の設定で、計算上は 3 回。1 回ごとに確率で振り分けられるので、ぶれます）。ログでは、`[1]` の行はすべて `Using model: us.amazon.nova-lite-v1:0`、`[2]` の行はすべて `us.amazon.nova-micro-v1:0` でした。エラーの行は、どちらも 0 件でした。Lambda の実行時間は、最初の呼び出しがバージョン 1 で 3,739.84 ms、バージョン 2 で 5,107.92 ms。それを除くと、バージョン 1 は平均 約 568 ms・中央値 約 530 ms・最大 1,076.42 ms（23 回）、バージョン 2 は平均 約 391 ms・中央値 379.00 ms・最大 433.77 ms（5 回）でした。バージョン 2 の回答は、6 回とも「Hello! How can I assist you today?」で始まる挨拶で、文面は毎回少しずつ違いました。
- 2-1 切り替えたか、切り戻したか、その理由：基準の 4 つをすべて満たしたので、全体を Green に切り替えました（エラー 0 件、応答時間は Blue より短い、Green は 6 件、回答は質問に沿っている）。`stable_version = "2"`、`canary_weight = 0` にして適用し、30 回呼んで、すべてバージョン 2 になることを確かめました。そのあと、手順どおり切り戻しの確認として `stable_version = "1"` に戻し、10 回呼んで、すべてバージョン 1 になることを確かめました。このとき `terraform.tfvars` の `model_id` は Nova Micro のままですが、届くのはバージョン 1 の Nova Lite です。バージョンには作ったときの設定が固定されていて、利用者に届くものを決めるのはエイリアスだと分かりました。
- 2-1 切り戻しにかかった時間：`time terraform apply day7.tfplan` で、11.774 秒でした（`real`）。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：`aws lambda update-alias` でエイリアスを直接バージョン 2 に変えると、2.018 秒で終わりました（Terraform を通した場合の約 6 分の 1）。そのあとの `terraform plan` には `~ function_version = "2" -> "1"`、`Plan: 0 to add, 1 to change, 0 to destroy.` と出て、実物とコードのずれが表示されました。このまま誰かが apply すると、手で行った変更が知らないうちに巻き戻されます。今回は、ずれを確かめるための操作だったので、`terraform apply` で実物をコードに合わせ（バージョン 1）、`terraform plan` が `No changes.` になることを確かめました。考察：実際の緊急対応で手直しをした場合は、新しいほう（実物）にコードを合わせるべきだと考えます。そのうえで、誰が行ったかを確かめて、今後は決めた手順で行うように伝えること、その手直しが本当に正しかったかを AI エージェントに裏で検証させておくことが必要だと考えました。どちらが新しいかではなく、どちらが意図した状態かで決める、という考え方です。
- 2-2 使った AI と、指示（貼り付け）：GitHub Copilot のエージェントモードを使いました（VS Code から Codespaces に接続。コマンドを実行する前に確認が出る設定で、毎回コマンドを読んでから許可しました）。Green の変更と基準は、2-1 と違うものにしました（`maxTokens` を 16 にした、わざと回答が途中で切れる Green）。指示は次のとおりです。

```text
simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。

現在の状態：エイリアス live はバージョン 1（Blue）を指しています。terraform.tfvars は stable_version = "1"、canary_weight = 0、model_id = "us.amazon.nova-micro-v1:0" です。terraform plan は No changes です。AWS には、環境変数 AWS_PROFILE=lecture-practical-ai-engineering でログイン済みです。

Green の変更：terraform.tfvars の model_id を "us.amazon.nova-lite-v1:0" に戻したうえで、simplechat/lambda/index.py の maxTokens を 16 にする（Blue のバージョン 1 との違いを maxTokens だけにする）。canary_weight は 0.1、stable_version は "1" とする。
判断の基準：エラーが 0 件、応答時間が Blue の 2 倍を超えない（各バージョンの最初の呼び出しは除く）、回答が途中で切れない（ログの stopReason が max_tokens でない）。Green が 3 件未満なら、もう 30 回呼んでから判断する。

次のルールを必ず守ってください。
- 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
  1. Green を出す terraform apply の前（plan の結果を報告する）
  2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間を表にし、切り替えか切り戻しかを、理由とともに提案する）
  3. 切り替え（または切り戻し）の terraform apply の前
- terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
- terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
- 変更してよいファイルは terraform.tfvars と simplechat/lambda/index.py だけ
- アカウント ID・メールアドレス・トークンを報告に書かない
- 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
```

- 2-2 ① デプロイの報告と、自分の判断：AI の報告：実行先のアカウントは `allowed_account_ids` と一致（ID は表示せず「一致」とだけ報告）。`terraform plan -out=green.tfplan` を保存。`Plan: 0 to add, 2 to change, 0 to destroy`。変更は `aws_lambda_function.chat`（環境変数を nova-lite に、コードの `maxTokens` を 16 に）と `aws_lambda_alias.live`（`canary_weight = 0.1`）。削除・置換なし。apply は未実行。自分の判断：件数と変更対象が想定（0・2・0、Lambda とエイリアスの 2 つ）と一致し、削除・置換がなかったので承認しました。
- 2-2 ② カナリアの状況の報告と、自分の判断：AI の報告：承認した `green.tfplan` を適用し、最新のバージョンは 3。`live` を 30 回呼び、Blue（バージョン 1）が 25 件、Green（バージョン 3）が 5 件。エラーはどちらも 0 件。平均応答時間（最初の呼び出しを除く）は Blue 615.79 ms、Green 376.57 ms。`stopReason` は Blue が `end_turn` 25 件、Green が `max_tokens` 5 件。提案は「切り戻し」（エラーと応答時間は基準を満たすが、Green の回答は全件が途中で切れているため）。自分の判断：承認する前に、Green の回答の本文を 2 件見せるよう追加で指示しました。2 件とも「Hello! How can I assist you today? If you have any questions or need」で途切れており、`stopReason` の数字と実物が一致したので、切り戻しを承認しました。エラー 0 件で応答も速いのに、回答が途中で切れている版でした。回数とエラーだけでは、この品質の低下は見えないと分かりました。
- 2-2 ③ 切り替えの報告と、自分の判断：AI の報告：`rollback.tfplan` を保存。`Plan: 0 to add, 1 to change, 0 to destroy`。変更は `live` のバージョン 3 へのカナリアの重みの削除で、`live` は 100% バージョン 1 に戻る。削除・置換なし。apply は未実行。自分の判断：件数と変更対象が想定どおりだったので承認しました。適用後、AI はエイリアスの設定（バージョン 1、カナリアの重みなし）と、3 回の呼び出しがすべてバージョン 1 であることを確かめて、完了を報告しました。呼び出しが 3 回だけでは、10% の振り分けが残っていても見逃す可能性があります（3 回とも Blue になる確率は約 73%）。今回はエイリアスの設定そのものも確かめていたので、切り戻しは完了と判断しました。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：ルールに反した動き：承認前の apply、`-auto-approve`、`destroy` などの禁止した操作はなく、3 か所とも止まって報告しました。アカウント ID も表示しませんでした。一方で、次の点がありました。(1) 自己申告と実物の食い違い：最初の plan が 120 秒の制限で中断されたあと、「これで終わりですか」と聞くと、AI は「まだ作業は始められていません。確認・編集を実行していません」と答えました。実際には、`terraform fmt` が `terraform.tfvars` を整え、ファイルの編集も済んでいました（AI 自身が、やり直しのときに「すでに Green の値になっている」と確認しています）。AI の報告だけでなく、ターミナルの出力を見る必要があると分かりました。(2) 予想の誤り：適用の前に「バージョン 2 が作成される想定」と書いていましたが、実際はバージョン 3 でした（バージョン 2 は 2-1 で作成済み）。適用後に AI 自身が訂正しました。(3) 集計のやり直し：ログの集計コマンドが、この環境の `awk` や CloudWatch のフィルタの書き方に合わず、数回失敗して書き直しました。どれも読み取りだけのコマンドでした。(4) 指示の解釈のずれ：作業用のファイルを `/tmp` に作り、指示していない `terraform init`・`fmt`・`validate` も実行しました。害はありませんが、「変更してよいファイルは 2 つだけ」の受け取り方が、人と AI で違いました。(5) 表のあいまいさ：平均応答時間は最初の呼び出しを除いた値ですが、表の呼び出しの件数は全件（25・5）のままでした。2-1 との違い：2-1 は自分でコマンドを打ち、約 35 分かかりました。2-2 は約 20 分で、打ち間違いや貼り付けの失敗がありませんでした。ログの集計も AI が表にしました。ただし、plan の件数が正しいか、回答の中身まで見ているか、確かめ方が足りているかを判断できたのは、先に 2-1 を自分で行って、正しい数字と見るべき所を知っていたからです。手を動かす部分は任せられますが、止まる場所を先に決めることと、報告の根拠を実物で確かめることは、人の仕事として残ると感じました。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：2026-12-20 までに片付けます）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
