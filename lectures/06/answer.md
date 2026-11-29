# 第6回 解答

## 演習

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：
  - `[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})`
  - `[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning S3 developer guide'})`
- 気づき・疑問：MCPでは、ツール名の先頭にサーバー名が付くため、複数のサーバーを使っていても、どのサーバーが提供するツールなのかを見分けやすいと感じました。ツールが増えても管理しやすいよう、サーバー名やツール名、説明文には一貫した命名・記述ルールを設けることが大切だと思いました。一方、似た用途のツールが複数ある場合、モデルはどのような基準で呼び出すツールを選ぶのでしょうか。また、ツールや引数の説明を日本語または英語で書くと、選ばれやすさに違いが出るのでしょうか。実際に条件をそろえて比べてみたいです。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装
- やったこと：`app/mcp_server.py` で `get_lecture_summary` と `make_quiz` をMCPツールとして公開しました。また、`app/tools.py` に `make_quiz(lecture, count)` を実装し、存在しない講義回や、1〜10の範囲外の問題数が指定された場合には、理由が分かるメッセージを返すようにしました。
- 結果：ツール一覧に `glossary_get_lecture_summary` と `glossary_make_quiz` が表示されました。「第2回では何を学びますか？」と質問すると `[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼び出され、「第99回のクイズを作って」と質問すると `[tool call] glossary_make_quiz({'lecture': 99})` が呼び出されました。存在しない回を指定した際には、「第99回のクイズは作れません。利用可能な回: 第1回、第2回、第3回、第4回、第6回、第7回」という結果が `[tool return]` としてモデルに返りました。
- 気づき・疑問：MCPのツールはさまざまなモデルやクライアントから使われるため、特定のモデルの解釈に頼らず、どの環境でも正しく使えるように設計する必要があると感じました。入力の範囲を確認し、説明や戻り値を明確にして、予防できる失敗を減らすことが大切だと思います。失敗が起きた場合も、原因と次にできることを伝えれば、モデルや利用者が対処しやすくなると感じました。説明付きの `return` と例外では、モデルやクライアントによって扱われ方にどのような違いが出るのか、比べてみたいです。
