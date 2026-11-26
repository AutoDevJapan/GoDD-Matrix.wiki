このページでは、同じ正式配布物を Codex と Claude Code のローカルプロジェクトに登録します。MCP は、AI アシスタントが外部ツールを呼び出すための接続方式です。ここでは、アシスタントが Node.js でサーバーを起動し、標準入出力でやり取りする方式（stdio）を使います。

## 用意するもの

- Node.js 20 以降と、使用するアシスタント（Codex または Claude Code）が動く環境。
- 作業するプロジェクトのフォルダー。Codex でプロジェクト設定を使うには、利用するプロジェクトを信頼済みにしてください。
- リポジトリの Actions を読み取れる GitHub アカウント、GitHub CLI（`gh`）、ZIP を展開する道具。GitHub CLI の初回利用時は `gh auth login` でサインインします。Actions は GitHub が自動でテストや配布物の作成を実行する機能です。
- ZIP の取得と、稼働時に固定版の `DESIGN.md` を取りにいくためのネット接続。

以下は Windows の PowerShell 用です。同じターミナルで上から順に作業します。Bash で登録する場合や、各ファイルを一つずつ検証する場合は、リポジトリの詳細手順を参照できます。 [配布物の検証と登録の詳細](https://github.com/AutoDevJapan/GoDD-Matrix/blob/main/documents/mcp-formal-host-registration.md)

## 1. 登録プランナーを入手する

登録プランナーは、正式サーバーの取得先を示し、手元のファイルを照合して両アシスタント用の設定を出す小さなプログラムです。

1. `CI` の実行一覧から `main` の対象コミットを開きます。同じ実行・試行（再実行ごとの番号）の品質ジョブと `Stage compiled MCP registration planner`、`Retain compiled MCP registration planner` が成功したことを確認します。 [CI の実行一覧](https://github.com/AutoDevJapan/GoDD-Matrix/actions/workflows/ci.yml)
2. `Retain compiled MCP registration planner` のログに出た ID で、保持期間内の `godd-matrix-planner-<checkout-sha>-<attempt>` を取得します。展開前の ZIP の SHA-256（ファイルの照合値）を、その実行で記録された値と比べます。PowerShell では `Get-FileHash -Algorithm SHA256 -LiteralPath $PlannerZip` で確認できます。`$PlannerZip` は保存した ZIP の絶対パスです。 [プランナー ZIP の例（GitHub へのサインインが必要）](https://github.com/AutoDevJapan/GoDD-Matrix/actions/runs/45524026382/artifacts/14982015967)
3. ZIP を専用フォルダーに展開します。`SOURCE.json` を開き、リポジトリ名、ビルドしたコミット、実行 ID、試行番号、ワークフローを GitHub 側の記録と比べます。続いて、8ファイルがそろっていることと、`SHA256SUMS` に載る7ファイルの照合値がそれぞれ一致することを確かめます。 [プランナーの内訳と照合手順](https://github.com/AutoDevJapan/GoDD-Matrix/blob/main/documents/mcp-formal-host-registration.md#verify-the-planner-zip)

## 2. 同じプランナーが指定するサーバーを入手する

PowerShell で、下の2つのパスを自分の環境に置き換えて実行します。`$PlannerDir` は `scripts` フォルダーがあるプランナーの展開先です。最初に表示される Node.js の版が `v20` 以上であることを確かめてください。

```powershell
$PlannerDir = 'C:\matrix\planner'
$NodeBin = 'C:\Program Files\nodejs\node.exe'
& $NodeBin --version
$PlannerScript = Join-Path $PlannerDir 'scripts/plan-mcp-hosts.mjs'

$raw = & $NodeBin $PlannerScript --release-info
if ($LASTEXITCODE -ne 0) { throw '配布物の情報を取得できませんでした。' }
$info = ($raw -join [Environment]::NewLine) | ConvertFrom-Json -ErrorAction Stop
$info
```

結果の `artifactUrl` が ZIP の取得先です。`release.runId` と `release.attempt` が示す試行を開き、`main` の手動実行が成功したことと、`Retain archive` のログに出た ID が `release.artifactId` と一致することを確認してください。Actions 上で保持期間、名前、バイト数、SHA-256 を照合してから、同じ ID の ZIP を取得します。この例では `--release-info` に対応するプランナーを使います。旧版の手順は取得先の詳細を参照してください。 [MCP artifact の実行一覧](https://github.com/AutoDevJapan/GoDD-Matrix/actions/workflows/mcp-artifact.yml) · [取得先の詳細](https://github.com/AutoDevJapan/GoDD-Matrix/blob/main/documents/mcp-formal-host-registration.md#obtain-and-verify-the-distribution)

保存した ZIP の長さと SHA-256 が `release` の値に一致することを確認します。続いて、ビルド来歴（どのワークフローとコミットがそのファイルを作ったかを示す署名付きの記録）を確認します。1行目をダウンロードしたサーバー ZIP の絶対パスに置き換えて実行してください。

```powershell
$ServerZip = (Get-Item -LiteralPath 'C:\matrix\ダウンロードしたサーバー名.zip' -ErrorAction Stop).FullName
if ((Get-Item -LiteralPath $ServerZip).Length -ne $info.release.archiveBytes) {
    throw 'ZIP のサイズが配布情報と一致しません。'
}
if ((Get-FileHash -LiteralPath $ServerZip -Algorithm SHA256).Hash -ine $info.release.archiveSha256) {
    throw 'ZIP の SHA-256 が配布情報と一致しません。'
}
gh attestation verify $ServerZip --repo AutoDevJapan/GoDD-Matrix --signer-workflow AutoDevJapan/GoDD-Matrix/.github/workflows/mcp-artifact.yml --source-ref refs/heads/main --source-digest $info.release.commit
if ($LASTEXITCODE -ne 0) { throw 'ビルド来歴を検証できませんでした。' }
```

ZIP が期限切れの場合は、取得済みで照合できる同じ ZIP か、後継の正式版と対応するプランナーを使ってください。プルリクエスト（変更を本体に取り込むための提案）で作る試験 ZIP は、テスト用です。

## 3. 展開し、設定を作る

サーバーを展開するための、まだ存在しない専用フォルダーと、利用するプロジェクトの絶対パスを決めます。プランナーに入っている `package.json` のひな形を、新しい専用フォルダーの直下に `package.json` としてコピーします。これで Node.js が配布物の `main.js` を正しい形式で読み込めます。サーバーの9ファイルは `godd-matrix-mcp` フォルダー内にまとまります。プロジェクトに既存の `package.json` がある場合も、この専用フォルダーを別に用意します。

```powershell
$ConsumerDir = 'C:\matrix\server'
$ProjectDir = 'C:\work\your-project'

New-Item -ItemType Directory -Path $ConsumerDir -ErrorAction Stop | Out-Null
Expand-Archive -LiteralPath $ServerZip -DestinationPath $ConsumerDir -ErrorAction Stop
Copy-Item -LiteralPath (Join-Path $PlannerDir 'documents/mcp-formal-module-scope.package.json.template') -Destination (Join-Path $ConsumerDir 'package.json') -ErrorAction Stop
$ArtifactDir = Join-Path $ConsumerDir 'godd-matrix-mcp'

$previousEncoding = [Console]::OutputEncoding
try {
    [Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)
    $raw = & $NodeBin $PlannerScript --node $NodeBin --platform win32 --artifact-dir $ArtifactDir --project-dir $ProjectDir
    if ($LASTEXITCODE -ne 0) { throw '構成を生成できませんでした。' }
    $plan = ($raw -join [Environment]::NewLine) | ConvertFrom-Json -ErrorAction Stop
} finally {
    [Console]::OutputEncoding = $previousEncoding
}

$plan.codexProjectToml
$plan.claudeProjectJson
```

プランナーが9ファイルと親の `package.json` を照合できると、上の2つの設定が表示されます。

## 4. プロジェクトで接続を確かめる

- **Codex** は、`codexProjectToml` の `godd-matrix-formal` の設定を、プロジェクトの `.codex/config.toml` に追加します。利用するプロファイルや上位の設定に同名の登録がある場合は、どの設定が適用されるか確認します。 [Codex の設定の優先順位](https://learn.chatgpt.com/docs/config-file/config-basic#configuration-precedence)
- **Claude Code** は、`claudeProjectJson` の `mcpServers` から `godd-matrix-formal` の項目を、プロジェクト直下の `.mcp.json` の `mcpServers` に追加します。新しい `.mcp.json` には表示された JSON 全体を使えます。同名の登録があるときは、有効になる設定を確認します。 [Claude Code の設定の優先順位](https://code.claude.com/docs/en/mcp#scope-hierarchy-and-precedence)

既存の設定を編集するときは、該当する項目の `command`、`args`、`env` と、Codex の `cwd` を生成結果に合わせます。旧設定が同名の HTTP 接続なら、どの設定ファイルが `url` などを指定しているか確かめ、置き換えられる場合だけ該当する接続設定を整理します。ほかのツールの設定や承認条件は引き継ぎます。 [両ホストの設定例](https://github.com/AutoDevJapan/GoDD-Matrix/blob/main/documents/mcp-formal-host-registration.md#run-the-verified-planner)

設定を読み込んだ CLI を対象プロジェクトで開き、会話の入力欄で `/mcp` を実行します。`godd-matrix-formal` が接続済みで、3つのツールが利用できることを確認してから、サンプルを実行します。対象プロジェクトでの受入状況は Issue に記録しています。 [MCP の使い方](https://github.com/AutoDevJapan/GoDD-Matrix/wiki/MCP%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9) · [両ホストでの受入状況](https://github.com/AutoDevJapan/GoDD-Matrix/issues/119)
