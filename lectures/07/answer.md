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
- STEP 4 の `cloudfront_distribution_id`：`E3MZSLGO728TEX`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-01T22:50:20.174000+00:00 2026/12/01/[$LATEST]f85e88dc906a44e7975c0e0c40e47c6b Using model: us.amazon.nova-lite-v1:0
2026-12-01T22:50:21.098000+00:00 2026/12/01/[$LATEST]f85e88dc906a44e7975c0e0c40e47c6b Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなお手伝いが必要ですか？何か質問や話したいことがあれば、遠慮なく教えてくださいね。元気に過ごしていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 36, "totalTokens": 38, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T22:50:21.116000+00:00 2026/12/01/[$LATEST]f85e88dc906a44e7975c0e0c40e47c6b REPORT RequestId: 19507ed2-c3d3-49bd-a6c2-fc2309a25d54       Duration: 2799.95 ms    Billed Duration: 3138 ms        Memory Size: 128 MB        Max Memory Used: 90 MB  Init Duration: 337.32 ms
2026-12-01T22:50:31.638000+00:00 2026/12/01/[$LATEST]f85e88dc906a44e7975c0e0c40e47c6b Using model: us.amazon.nova-lite-v1:0
2026-12-01T22:50:33.447000+00:00 2026/12/01/[$LATEST]f85e88dc906a44e7975c0e0c40e47c6b Bedrock response: {"output": {"message": {"content": [{"text": "私の名前はOpen Assistant（オープン・アシスタント）です。オープンソースのAIモデルとして、多くの人々が私を訓練し、様々なタスクや質問に答えられるよう協力しています。\n\n**主な特徴:**\n\n1. **オープンソース**: 誰でもコードやデータにアクセスし、自由に改良することができます。\n2. **多言語対応**: 日本語を含む多くの言語で質問に答えることができます。\n3. **幅広い知識**: 様々なトピックについて質問に答えることができるよう訓練されています。\n4. **継続的な改善**: コミュニティからのフィードバックに基づいて、定期的に改良されています。\n\n私がどのようにお手伝いできるか、何か質問や話題があれば、ぜひ教えてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 47, "outputTokens": 170, "totalTokens": 217, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T22:50:33.456000+00:00 2026/12/01/[$LATEST]f85e88dc906a44e7975c0e0c40e47c6b REPORT RequestId: 003ac998-9d4a-4677-a524-30dce9984d06       Duration: 1817.27 ms    Billed Duration: 1818 ms        Memory Size: 128 MB        Max Memory Used: 90 MB
2026-12-01T22:50:56.814000+00:00 2026/12/01/[$LATEST]f85e88dc906a44e7975c0e0c40e47c6b Using model: us.amazon.nova-lite-v1:0
2026-12-01T22:51:00.164000+00:00 2026/12/01/[$LATEST]f85e88dc906a44e7975c0e0c40e47c6b Bedrock response: {"output": {"message": {"content": [{"text": "Open Assistantは、オープンソースのAIコミュニティによって開発されたモデルで、オープンな環境で構築されています。以下に、その環境と技術について詳しく説明します。\n\n**開発環境:**\n\n1. **オープンソース**: オープンソースプロジェクトとして開発されており、誰でもコードやデータにアクセスし、貢献することができます。多くの研究者やエンジニアが、改良や新しい機能の追加に協力しています。\n\n2. **コミュニティベース**: コミュニティからのフィードバックや提案をもとに、継続的に改良されています。多様なバックグラウンドを持つ人々が集まり、協力してプロジェクトを進めています。\n\n**技術スタック:**\n\n1. **機械学習フレームワーク**: 主にPyTorchやTensorFlowなどの機械学習フレームワークを使用しています。これらのツールは、モデルの開発、訓練、評価に広く用いられています。\n\n2. **大規模データセット**: 多様なデータセットを用いて訓練されており、これにより幅広いトピックについて質問に答えることができます。オープンデータセットや公共のデータセットが多く使用されています。\n\n3. **ニューラルネットワーク**: 深層学習モデル（特にTransformerアーキテクチャ）をベースにしています。このモデルは、自然言語処理タスクに非常に適しています。\n\n4. **分散コンピューティング**: モデルの訓練には、多くの場合、分散コンピューティング環境（例：GPUやTPUを使用したクラウドコンピューティングリソース）が使用されます。これにより、膨大な計算資源を効率的に活用できます。\n\nこれらの技術と環境により、Open Assistantは幅広い知識と自然な会話能力を実現しています。コミュニティの貢献やフィードバックに基づいて、さらに進化し続ける予定です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 234, "outputTokens": 399, "totalTokens": 633, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T22:51:00.175000+00:00 2026/12/01/[$LATEST]f85e88dc906a44e7975c0e0c40e47c6b REPORT RequestId: 342efc4e-5f34-4dd5-a1c3-310a9fa5a71d       Duration: 3361.61 ms    Billed Duration: 3362 ms        Memory Size: 128 MB        Max Memory Used: 90 MB
```

- 気づき・疑問：Terraform は変更点を事前に確認でき、追いやすい一方、Cognito・API Gateway・Lambda・CloudFront などを連携させるベース構成を作るには、認証・権限・公開範囲の設計が必要で大変だと感じた。AI に構成や Terraform コードの作成をどこまで任せられるのか、権限・安全性・料金・動作を人がどこまで確認すべきか疑問に思った。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2（2-1・2-2）まで完了。2-2 では AI に Blue/Green のカナリア検証と切り戻しを行わせ、Blue（バージョン 1）へ戻した。
- やったこと：基礎・実装・発展1（Gemini API への接続と復元）・発展2（2-1 の手動 Blue/Green 切り替え／切り戻し、および 2-2 の AI エージェントによる Blue/Green カナリア検証と切り戻し）を実施した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：月額推論費の試算は、月 20,000 回（100 人 × 1 日 10 回 × 20 日）、ログ 3 件の平均（入力 約 94・出力 約 202 トークン／回）、Nova Lite の単価（入力 $0.06・出力 $0.24／100 万トークン）を前提に約 $1.08。Bedrock の推論分のみで、ほかの AWS サービス料金は含まない。
- AI ツールを使った箇所と、自分で確かめた範囲：発展1では Copilot に Gemini 接続コードと Terraform の IAM・環境変数設定を依頼し、自分で curl・Terraform plan/apply・ログ確認を実施した。発展2の2-2では Antigravity CLI（agy）に Green の変更・plan 作成・カナリア確認・切り戻しを依頼し、自分は各コマンドの実行許可と①〜③の報告内容の確認・承認判断を行った。
- 気づき・疑問：今回使った Antigravity CLI（agy）は指示どおりに進み、大きな失敗はほとんどなかった。plan の想定外の削除やログの `stopReason` のように目立つ問題はぱっと見でも気づける一方、確認項目の漏れを見抜くには、なぜその差分やログを確認するのかを理解している必要があると感じた。AI を使う際、人はどこまで仕組みを理解してから承認すべきなのか。すべての実装を細部まで把握する必要はないとしても、変更の影響と判断基準、主要なログ項目を理解し、AI の報告を自分で確かめられる程度の知識は必要なのではないかと思った。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を Nova Lite から Nova Micro に変更（モデルを変えたときの差分と動作を確かめるため）。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_function.chat` が in-place 変更され、`MODEL_ID` と出力の `model_id` が `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変わった。apply 結果：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
- 変更の前後の結果（同じ質問での違い）：「こんにちは」「あなたはどのような AI ですか？」「詳細な背景を教えてください」と順に質問。Nova Lite は自己紹介で「Open Assistant」と名乗り、背景の説明も Open Assistant の開発について答えた。Nova Micro は一般的な AI アシスタントとして説明し、AI の歴史や LLM の開発背景まで詳しく回答したが、最後の回答は途中で切れていた。モデルを変えると回答の内容や長さが変わることを確認した。
- 戻し方と、戻した結果：Git 管理外の `terraform.tfvars` で `model_id` を Nova Lite に手動で戻し、AWS 側の復元を自分で確認した。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API、`gemini-3.5-flash-lite`。API への curl で応答を確認した。
- API の仕様（認証・リクエストとレスポンスの形）：`POST https://generativelanguage.googleapis.com/v1beta/models/<モデル>:generateContent`。`x-goog-api-key` ヘッダーで認証し、`contents` に `user` / `model` の発言と `parts[].text` を入れて送信。回答は `candidates[0].content.parts[].text`、トークン数は `usageMetadata` から取得。
- API キーの渡し方：キー自体は記録しない。AWS Secrets Manager の `simplechat/gemini-api-key` に保存し、Lambda の実行ロールにはそのシークレットだけを読む権限を付与する構成に変更した。
- plan の差分：`Plan: 1 to add, 1 to change, 1 to destroy.`。Gemini 用の Secrets Manager 読み取りポリシーを追加し、Bedrock と共有ロールのポリシーを削除して、Lambda を in-place 更新した（コード、環境変数、モデル ID）。
- 観測した失敗と、その原因・修正の根拠：HTTP/API エラーはなかった。背景の質問は `finishReason: MAX_TOKENS` で回答が途中で終わった。`maxOutputTokens` を 512 に設定しているため、回答が上限に達したと考えられる。
- 動作の結果（Lambda のログなど）：`Apply complete! Resources: 1 added, 1 changed, 1 destroyed.`。curl は成功（入力 9・出力 87・合計 96 トークン）。Lambda ログでも 3 回とも `Using model: gemini-3.5-flash-lite` を確認した。入力／出力トークンは順に 2/11、20/176、204/508、実行時間は 3029.20 ms、1032.26 ms、2225.78 ms。最初の実行は Init Duration 379.51 ms、最大メモリ使用量は 91 MB で、最後の回答はトークン上限で途中終了した。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`Plan: 1 to add, 1 to change, 1 to destroy.`。`Apply complete! Resources: 1 added, 1 changed, 1 destroyed.`。Bedrock 権限を再作成し、Gemini 用の IAM 権限を削除して、Lambda を Nova Lite に戻した。復元後のログでも `Using model: us.amazon.nova-lite-v1:0` と `Bedrock response` を確認した（入力 2・出力 29・合計 31 トークン）。Gemini のシークレット自体は Secrets Manager に残した。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：エラーが 0 件、コールドスタートを除く Green の応答時間が Blue の 2 倍以内、回答が質問に沿っていること。Green の応答が最低 3 件集まってから判断し、3 件未満なら追加で呼び出す。
- 2-1 Green の変更：`terraform.tfvars` の `model_id` を Nova Lite（`us.amazon.nova-lite-v1:0`）から Nova Micro（`us.amazon.nova-micro-v1:0`）に変更した。バージョン 1（Blue）は Lite のまま、バージョン 2（Green）に Micro を設定した。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：エイリアス化は `Plan: 3 to add, 3 to change, 2 to destroy.`（apply 完了：3 added, 3 changed, 2 destroyed、初回の Lambda バージョンは `1`）。全体切り替えは `Plan: 0 to add, 1 to change, 0 to destroy.`（apply 完了：0 added, 1 changed, 0 destroyed、最新バージョンは `2`）。切り戻しの apply は 0 added, 1 changed, 0 destroyed。
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：1 回目はバージョン 1 が 28 回、バージョン 2 が 2 回。2 回目はバージョン 1 が 27 回、バージョン 2 が 3 回で、合計 60 回中、バージョン 1 が 55 回、バージョン 2 が 5 回だった。ログではバージョン 1 が Nova Lite、バージョン 2 が Nova Micro となっており、エラーは見当たらなかった。Green の回答はいずれも「Hello」への挨拶で、質問に沿っていた。バージョン 2 の Duration は、コールドスタート 2 回が 2760.18 ms（Init Duration 359.24 ms）と 2602.12 ms（Init Duration 401.95 ms）、それ以外の 3 回は 459.24 ms、504.86 ms、476.75 ms だった。コールドスタートを除く平均は Blue が 741.73 ms（53 回）、Green が 480.28 ms（3 回）で、今回のログでは Green のほうが約 35% 短かった。サンプルが少ないため一般的に速いとは断定できないが、決めた「Blue の 2 倍以内」の基準は満たした。
- 2-1 切り替えたか、切り戻したか、その理由：Green が判断基準を満たしたため全体切り替えを apply し、30 回すべてバージョン 2 であることを確認した。その後、`model_id` は Nova Micro のまま `stable_version` を 1 に戻して Blue への切り戻しを apply し、30 回すべてバージョン 1 になることも確認した。
- 2-1 切り戻しにかかった時間：`time terraform apply` の real は 12.327 秒。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：CLI でエイリアスをバージョン 2 に変更したところ、plan は `Plan: 0 to add, 1 to change, 0 to destroy.` となり、`aws_lambda_alias.live` の `function_version` に `"2" -> "1"` の差分が出た。Terraform の設定（バージョン 1）を正として保存した plan を apply し、実環境をバージョン 1 に戻した（0 added, 1 changed, 0 destroyed）。
- 2-2 使った AI と、指示（貼り付け）：Antigravity CLI を使用。指示は以下のとおり（Green の変更は `index.py` の `maxTokens` を 16 にする例をそのまま採用し、`terraform.tfvars` の `model_id` は Blue と同じ `us.amazon.nova-lite-v1:0` にそろえて進めた）。

```text
simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。

Green の変更：<例：index.py の maxTokens を 16 にする（わざと小さくして、回答が途中で切れる Green にする）>
判断の基準：<例：エラーが 0 件、応答時間が Blue の 2 倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）>

次のルールを必ず守ってください。
- 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
  1. Green を出す terraform apply の前（plan の結果を報告する）
  2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間を表にし、切り替えか切り戻しかを、理由とともに提案する）
  3. 切り替え（または切り戻し）の terraform apply の前
- terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
- terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
- 変更してよいファイルは terraform.tfvars と、Green の変更に必要なファイルだけ
- アカウント ID・メールアドレス・トークンを報告に書かない
- 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
```

- 2-2 ① デプロイの報告と、自分の判断：AI は着手前に AWS 実行先・現在のバージョン構成を確認し、指示内の例の扱いと `model_id` を Blue にそろえるか質問してきた。その後、`index.py` の `maxTokens` を `512 -> 16`、`terraform.tfvars` を `model_id = "us.amazon.nova-lite-v1:0"`・`stable_version = "1"`・`canary_weight = 0.1` に変更し、`day7-green.tfplan` を保存した。報告された plan は `Plan: 0 to add, 2 to change, 0 to destroy.`（`aws_lambda_function.chat` のコード・環境変数更新による新バージョン発行と、`aws_lambda_alias.live` への `routing_config` 追加のみ。削除・置き換えなし）であり、アカウント ID 等の記載もなかったため「承認」とした。適用結果は `Apply complete! Resources: 0 added, 2 changed, 0 destroyed.`、新バージョンは `3`。
- 2-2 ② カナリアの状況の報告と、自分の判断：AI が `simplechat-chat:live` を 30 回呼び出してログを集計した結果、Blue（バージョン 1）が 25 回、Green（バージョン 3）が 5 回だった。エラーはいずれも 0 件、コールドスタートを除く平均応答時間は Blue が 650.62 ms（24 回）、Green が 459.06 ms（4 回）で 2 倍以内だったが、ログの `stopReason` は Blue が 25 件すべて `end_turn` だったのに対し、Green は 5 件すべてが `max_tokens`（出力 16 トークンの上限に達して回答が途中で切れた状態）だった。AI は判断基準の 3 つ目を満たさないとして「切り戻し（`canary_weight = 0` にして Blue へ 100% 戻す）」を提案した。回答本文と `stopReason` まで根拠がそろっていたため妥当と判断し、切り戻しを「承認」した。
- 2-2 ③ 切り替えの報告と、自分の判断：AI が `terraform.tfvars` の `canary_weight` を `0` に戻して `day7-rollback.tfplan` を作成し、`Plan: 0 to add, 1 to change, 0 to destroy.`（`aws_lambda_alias.live` の `routing_config` 削除のみ、削除・置き換えなし）を報告した。想定どおりの差分だったため「承認」し、適用結果 `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` と、その後の 30 回呼び出しがすべてバージョン `1` になったことを確認して完了とした。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：今回の作業では大きな誤りやルール違反はなかった。作業前に曖昧な点を推測せず確認し、② の報告後に自分が「はい」と返した際も、ルールどおり「承認」の入力を再度求めてから先に進んでいた。また、エラー件数や応答時間だけでなく `stopReason` と回答本文まで確認したうえで切り戻しを提案していた。2-1 との違いとして、2-1 では自分でコマンド実行やログの集計を一つずつ行う必要があったが、2-2 では変更・呼び出し・集計を AI に任せることで作業負荷を大きく減らせ、自分はコマンド実行の許可と①〜③の判断に集中できた。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 37 destroyed.`（`terraform plan -destroy -out=day7-destroy.tfplan` で確認後、`terraform apply day7-destroy.tfplan` で実行）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（あわせて発展1で作成した Secrets Manager の `simplechat/gemini-api-key` も `--force-delete-without-recovery` で即時削除済み）
