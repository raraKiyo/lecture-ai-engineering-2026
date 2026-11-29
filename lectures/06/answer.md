# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets overview', 'topics': ['general']})
- 気づき・疑問： aiエージェントなどを使ってプログラムをする時に通路を呼び出していることは知っていたがここまで明示的に呼び出してログを見てみるとLLMの発展以外でもできることがたくさんあると感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：MCPサーバー設定に自作サーバー、fetchサーバー、AWSサーバーを追加した。最初はpytest失敗していたがラベルファイル末尾への不要なコマンド混入が原因だったので治った。
- 結果：追加したツールが呼び出されていることが確認できた。
- 気づき・疑問：サーバー側のファイルを少し変更するだけで外からツールが使えることが分かった。
