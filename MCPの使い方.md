登録した `godd-matrix-formal` は、業種・色・雰囲気を決め、条件が一致するデザイン仕様を探し、AI に渡すプロンプトを作ります。手元の Codex または Claude Code で登録と接続を済ませてから試してください。 [MCP の導入](https://github.com/AutoDevJapan/GoDD-Matrix/wiki/MCP%E3%81%AE%E5%B0%8E%E5%85%A5)

## 中華料理店向けの例を試す

対象プロジェクトを開いたアシスタントの入力欄に、次のように指示します。

> `godd-matrix-formal` を使ってください。業種は「中華料理店」、色は `lt-h17`、雰囲気は「静穏」です。同じ入力で `godd_matrix_decide_axes`、`godd_matrix_select_cells`、`godd_matrix_compose` を順に実行して、各ツールの結果を見せてください。

| ツール | 結果で確認すること |
| --- | --- |
| `godd_matrix_decide_axes` | `resolved` が `true`。確定した条件 `context` に、業種コード `7623`、色 `lt-h17`、雰囲気 `calm` が出ます。 |
| `godd_matrix_select_cells` | 候補 `candidates` にセル `7623_lt-h17_calm` が出ます。セルは、業種・色・雰囲気の組み合わせです。 |
| `godd_matrix_compose` | `prompt.systemPrompt` と `prompt.userPrompt` に指示文が出ます。`prompt.provenance` が `materialized` なら、カタログに記録されたデザイン本文を組み込んだ結果です。 |

3つの結果の `snapshot` には、使ったカタログの固定版（コミットと各ファイルの照合値）が表示されます。例と異なる版を使う場合は、版と候補を確認してください。 [参照データの例](https://github.com/AutoDevJapan/GoDD-Design-Systems/blob/7d3ed9a3d171fee1b3f63f62ac73b71e102e8892/design-md/7623/lt-h17/calm/DESIGN.md)

## 結果が見つからない場合

- `industry` には業種名または日本標準産業分類のコードを入力します。`color` と `mood` にはカタログ内の日英の名前か、`lt-h17`・`calm` のような識別名（slug）を使います。任意の `tags` には用途などの短いタグを渡せます。
- `resolved` が `false` なら、`unresolved` に表示された条件を見ます。「ライトトーンの青」のように同じ名前に複数の候補がある場合は、戻ってきた候補の識別名を一つ選んで再実行します。色や雰囲気を省略した場合は追加で指定してください。
- 条件が決まって候補が空の場合、正式な設定での合成は `unavailable` を示し、指定した条件から作った指示文を返します。カタログの本文付きの結果が必要なら、候補が見つかる条件を指定してください。

## 照合エラーの読み方

カタログが固定版と合わないとサーバーは接続前に止まります。サーバーの起動ログで、不一致になったファイルを確認してください。配布物と設定が同じ版を参照しているか確かめ、検証済みの ZIP から展開し直します。

本文の照合値が一致しない場合は、その本文を使う合成が失敗します。`snapshot` のコミットと、設定の `GODD_DS_BASE` が指す本文の取得先を確認してください。初期設定では固定コミットの本文を読みます。 [照合ルールと受入状況](https://github.com/AutoDevJapan/GoDD-Matrix/issues/119)
