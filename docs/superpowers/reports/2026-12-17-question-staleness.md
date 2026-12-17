# Claude Code 問題集 陳腐化検出レポート（stale）

- 実行日: 2026-12-17
- 基準: main 2f94dff（2026-09-29）時点の問題集（8領域・実測610問）。2026-09-29以降の変更を重視して照合
- 版: 確定版（2026-12-17 補完・再開後）。初版で未読だった6領域の changelog を第1節の方法で再照合し、第12節に変更点をまとめた。第2〜10節は初版の記述のまま残し、判定が変わった項目は第12節を正とする
- モード: `stale`（全領域・事実照合のみ。スタイル・偏り・重複・読解は対象外）
- 本レポートは指摘の一覧。レポート確定時点（段階1）では `data/questions/*.json` は変更していない。JSONへの反映結果（適用した修正・削除・追加）は第13節に追記する
- 情報源: README.md「問題の追加・更新時に参照する情報源」に従い、公式ドキュメント（https://code.claude.com/docs/en/ 配下）と公式changelog（https://code.claude.com/docs/en/changelog）を一次情報とした。二次情報のみを根拠にした指摘はない

## 0. サマリ

| 領域 | 問題数 | 指摘項目数 | 修正 | 削除候補 | 保留 | 未確認 |
|---|---|---|---|---|---|---|
| basic-operations | 77 | 14 | 13 | 1 | 0 | 第10・12節 |
| feature-usage | 81 | 11 | 11 | 0 | 0 | 第10・12節 |
| harness-design | 74 | 4 | 3 | 0 | 1 | 第10・12節 |
| prompt-design | 79 | 4 | 4 | 0 | 0 | 第10・12節 |
| recent-features | 61 | 8 | 7 | 0 | 1 | 第10・12節 |
| security-permissions | 82 | 11 | 8 | 1 | 2 | 第10・12節 |
| slash-commands | 76 | 9 | 5 | 0 | 4 | 第10・12節 |
| token-efficiency | 80 | 11 | 11 | 0 | 0 | 第10・12節 |
| 合計 | 610 | 72 | 62 | 2 | 8 | — |

- 問題数は実データ（`data/questions/*.json` の `questions` 配列長）の実測値で、合計610問・ID一意610。初版は feature-usage を82（実81）、prompt-design を78（実79）、recent-features を62（実61）と誤記しており、合計が611になっていた。ID欠番の数え違い（feature-065 欠番など）が原因。指摘件数には影響しない
- 「指摘項目数」は事実の食い違いとして挙げた項目の数。1項目が複数IDにまたがる場合がある（例: basic-068/077）。重要度は「修正」のうち、正解が複数成立する・正解が誤りになるものが高く、解説の補足で足りるものが軽微
- 推奨対応が「修正または削除候補」とされた項目（basic-043、token-005、token-008）は「修正」に数え、削除候補の併記を各項目に残した。「保留」は slash-052 のように削除候補を併記したものも含む。保留と未確認の違い: 保留＝事実の食い違いは見つかったが正誤の確定または修正方針の確定に至っていないもの、未確認＝公式で確認できなかったもの
- 「未確認」は公式で確認できなかった事項で、指摘件数には含めない（第10節。補完で解消・変更されたものは第12節。列は件数でなく参照先を示す）

### 最優先で承認を求めるべき候補（正解が複数成立／正解が誤りになる／機能が現行で成立しない）
- security-061: Ctrl+Eの権限説明機能と `permissionExplainerEnabled` が v2.1.257 で削除済み（削除候補）
- basic-038: `subagentStatusLine` 設定が v2.1.323 で削除済み（削除候補。補完で新規確定）
- token-072: アイドル時の自動コンパクションが v2.1.290 から実在し、誤答選択肢が事実になった（補完で新規）
- basic-002, basic-017: 誤答選択肢が実在のエイリアスで、正解が複数成立
- basic-063: Ctrl+L二度押しの `/clear` が v2.1.238 で廃止済み（正解が入れ替わる）
- feature-052: 出力スタイルの切替が次メッセージから反映（v2.1.251以降）となり、誤答選択肢が正しい記述になった
- security-081: PermissionRequest hookの出力形式と3値の前提が誤り
- token-005: 既定モデルが Opus 5.5 になり「日常的な既定はSonnet」が公式と逆
- recent-079: 現行モデルは Fable 5.2（問題は Fable 5.1 前提）
- slash-041: `/effort` の `ultracode` がeffortレベルではなく独立トグルになった

## 1. 検査範囲と制約（重要）

- 全領域を領域ごとに独立したサブエージェント（計8）で並列照合した。各領域の全問題を照合対象とした
- **初版のchangelog読取り範囲は領域ごとに異なり網羅的でなかった**（WebFetchで取得できた先頭部分のみ）。初版の範囲: harness-design は 2.1.285〜2.1.351（約90万文字目まで）、slash-commands は 2.1.351〜2.1.271（2.1.342〜344欠落）、basic-operations は 2.1.351〜2.1.341 の一部のみ、feature-usage は 2.1.334〜2.1.351 のみ、prompt-design・security-permissions・token-efficiency は 2.1.339〜2.1.351（2.1.342〜344欠落）のみ、recent-features は v2.1.351〜v2.1.330 付近まで
- **補完（2026-12-17 再開）の方法**: 公式 GitHub の `CHANGELOG.md`（anthropics/claude-code, 約169万文字・日付なし）を `curl` で1回だけ取得し、版見出し単位で分割した。各領域の問題文・選択肢・解説から機械的に抽出した識別子（コマンド・環境変数・フラグ・設定名・ハイフン付き名称）に一致する箇条書き（hits）と、識別子に一致しなくても Removed／deprecated／renamed／no longer／default 変更を含む箇条書き（generic）を、領域ごとのサブエージェントが全件読んで問題全文と照合した。照合範囲は、basic-operations が 2.1.186〜2.1.351、feature-usage・prompt-design・recent-features・security-permissions・token-efficiency が 2.1.280〜2.1.351（いずれも初版の未読期間を包含）。候補の裏取りは公式ドキュメント（https://code.claude.com/docs/en/ と https://platform.claude.com/docs/en/ 配下）のみ
- **補完後も残る制約**: (1) 識別子にも generic の語にも当たらない changelog 行は読んでいない（領域外の変更・Fixed の細部など。識別子を含まない純粋な仕様変更は検出できない可能性がある）。(2) 公式ドキュメントの一部は取得上限で後半未読（hooks 後半、mcp 後半、settings-reference 後半約39万字、sub-agents 末尾）。(3) 変更履歴に日付がないため、changelog の版と日付の対応は初版の記述に依存する。(4) harness-design・slash-commands は初版で 2026-09-29 以降を連続確認済みのため再照合していない
- changelog未読の期間は、各機能ページの「Requires vX / Before vX / Removed in vX」注記と照合して補った（初版）。補完後は上記の方法で全期間をカバーした
- WebFetchの内部要約を経由した取得が含まれる。数値・版番号は原則として機能ページの記述と突き合わせたが、要約由来の取りこぼしを完全には排除できない
- Anthropic Engineering Blog・Academy・資格制度由来の問題は、現行ドキュメントで裏取りできる範囲に限って照合した。照合できなかったものは第10節の未確認に分けた

## 2. basic-operations（77問・指摘14項目。初版12＋補完2）

検査範囲: basic-001〜077の全問。読んだ公式URL: changelog、cli-reference、interactive-mode、commands、checkpointing、sessions、statusline、fullscreen、terminal-config、tools-reference、env-vars、permission-modes、permissions、memory、scheduled-tasks、agent-view、sub-agents（先頭10万字）、prompt-caching、overview、how-claude-code-works、settings-reference（先頭10万字）（すべて https://code.claude.com/docs/en/ 配下）。

指摘一覧:

1. basic-002（修正）
   - 古い点: 誤答選択肢の `/reset`・`/new` も `/clear` の正式エイリアスで、正解が複数成立
   - 現行仕様: `/clear [name]` のAliasesは `/reset`, `/new`
   - 根拠: https://code.claude.com/docs/en/commands
2. basic-017（修正）
   - 古い点: 誤答の `/undo` と `/checkpoint` はどちらも `/rewind` のエイリアスで、正解が複数成立
   - 現行仕様: `/rewind` のAliasesは `/checkpoint`, `/undo`（checkpointingページにも「`/rewind` or its alias `/undo`」）
   - 根拠: https://code.claude.com/docs/en/commands 、https://code.claude.com/docs/en/checkpointing
3. basic-063（修正・正解が入れ替わる）
   - 古い点: 「Ctrl+Lをもう一度押すと `/clear` 相当が実行される」
   - 現行仕様: Ctrl+Lは再描画のみ。Before v2.1.238 では2秒以内の二度押しで `/clear` が走ったが、現在は走らない
   - 根拠: https://code.claude.com/docs/en/fullscreen 、https://code.claude.com/docs/en/interactive-mode
4. basic-064（修正）
   - 古い点: `/btw` の回答オーバーレイで `f` を押すと「新しいセッションへフォーク」し元セッションは `/resume` で参照、という記述
   - 現行仕様: `f` は forked subagent を起動。利用者は現在のセッションに留まり、フォークはプロンプト下のパネルで確認。ローカルセッションのみ
   - 根拠: https://code.claude.com/docs/en/interactive-mode （Side questions with /btw）
5. basic-068 と basic-077の解説（修正）
   - 古い点: 「サブエージェント所有のバックグラウンドコマンドは60分で終了。`CLAUDE_SUBAGENT_BG_SHELL_MAX_MS` で調整」
   - 現行仕様: 当該環境変数は v2.1.260 で削除（no-op）。現行の時間制限は無人セッション（`-p`、SDK、CI、クラウド）のみに適用され、既定30分（`-p` のテキスト指定は10分）、最大2時間。ローカル対話セッションに制限なし（v2.1.288以降）。5GB超・メモリ逼迫かつ30分アイドルでの終了は現行どおり。basic-068の誤答「30分超で一律終了」は無人セッションでは部分的に真になるため言い回しの見直しが必要
   - 根拠: https://code.claude.com/docs/en/env-vars 、https://code.claude.com/docs/en/tools-reference 、https://code.claude.com/docs/en/interactive-mode
6. basic-075（修正）
   - 古い点: 「800文字を超える（または2行を超える）」の「2行」
   - 現行仕様: 800文字超、または3行超で折りたたまれる
   - 根拠: https://code.claude.com/docs/en/terminal-config （Paste large content）
7. basic-043（修正。削除候補を併記）
   - 古い点: 「スマートフォン向けネイティブアプリという形態は案内されていない」という前提
   - 現行仕様: 「Available on desktop browsers and the Claude app for iOS and Android」。Claude mobile appでWebセッションを開始でき、Remote Controlでスマホから継続できる
   - 根拠: https://code.claude.com/docs/en/overview
   - 推奨: 誤答候補を別の非対応環境に差し替える。差し替えが難しければ削除候補
8. basic-050の解説（修正・軽微）
   - 古い点: 「`permissions.additionalDirectories` はファイルアクセスのみで設定を一切読み込まない」
   - 現行仕様: v2.1.349以降、`.claude/settings.local.json` に列挙したディレクトリから skills/commands/agents を読み込める。正解（選択肢2）は引き続き有効
   - 根拠: https://code.claude.com/docs/en/permissions
9. basic-024の解説（修正・軽微）
   - 古い点: 「rmやmvなどbashコマンドによるファイル変更は追跡対象外」という断定
   - 現行仕様: Claudeが編集ツールで一度編集したファイルは、その後のBashによる変更も `/rewind` で戻せる。Bashだけが変更したファイルは追跡されない
   - 根拠: https://code.claude.com/docs/en/checkpointing
10. basic-071の解説（修正・軽微）
    - 古い点: 「Opus 4.8・Sonnet 5・Fable 5・Mythos 5以降ではリストが空」
    - 現行仕様: タスク追跡ツールが既定で有効なのは Opus 4.7, Sonnet 4.6, Haiku 4.5 およびそれ以前のみで他はオプトイン。バックグラウンド・クラウドセッションでは全モデルで有効。`CLAUDE_CODE_ENABLE_TODO_TOOLS=1`（v2.1.233以降）でオプトイン可。個別モデル名の記述は公式で確認できなかった
    - 根拠: https://code.claude.com/docs/en/tools-reference 、https://code.claude.com/docs/en/interactive-mode
11. basic-014の解説（修正・軽微）
    - 古い点: 「Routines」という呼称
    - 現行仕様: 「cloud scheduled tasks, formerly routines」。コマンドは `/schedule`
    - 根拠: https://code.claude.com/docs/en/scheduled-tasks 、https://code.claude.com/docs/en/commands
12. basic-034（修正推奨・一部未確認）
    - 古い点: `used_percentage` の分母に関する説明がない
    - 現行仕様: ローカルセッションでは `total_input_tokens` を auto-compact ウィンドウに対する割合で表す。auto-compact無効時は `context_window_size` に対する割合。v2.1.336より前は `context_window_size` に対する割合。正解の「入力側3種のトークンの合計のみ」が現行の式と一致するかは未確認
    - 根拠: https://code.claude.com/docs/en/statusline

指摘なし（照合済み）: basic-001, 003〜013, 015, 016, 018〜023, 025〜031, 033, 035〜037, 039〜042, 044〜049, 051〜058, 061, 065, 066, 070, 073, 074。

## 3. feature-usage（81問・指摘11項目。初版9＋補完2）

検査範囲: feature-001〜082の全81問（feature-065は欠番）。読んだ公式URL: changelog、hooks、skills、sub-agents、mcp、managed-mcp、memory、checkpointing、statusline、output-styles、plugins-reference、agent-teams、sandboxing、sandbox-reference、sandbox-setup、interactive-mode、permission-modes、commands、github-actions、agent-sdk/overview、headless、routines（すべて https://code.claude.com/docs/en/ 配下）。changelogは2.1.334〜2.1.351のみ。

指摘一覧:

1. feature-052（修正・優先度高）
   - 古い点: 正解（`keep-coding-instructions: true`）の解説の「変更はシステムプロンプトの書き換えのため `/clear` または新規セッションを経てから反映される」。選択肢3「切り替えると既存会話の途中からでも即座に反映され、`/clear` や新規セッションを挟む必要はない」を誤答としている
   - 現行仕様: 「When you switch styles mid-session, Claude uses the new style starting with your next message. Before v2.1.251, the new style applied only after you ran `/clear`」。選択肢3は現在正しい記述で、正解が2つになっている。出力スタイルファイルを編集した場合はターミナルでは起動時にファイルを読むため再起動が必要
   - 根拠: https://code.claude.com/docs/en/output-styles
2. feature-066（修正）
   - 古い点: 解説の `notificationType`
   - 現行仕様: Notification hookの入力JSONのフィールドは `notification_type`（snake_case）。Notification hookが通知をブロック・変更できない点は正しい
   - 根拠: https://code.claude.com/docs/en/hooks
3. feature-054（修正）
   - 古い点: 正解「rmやmvなどBashコマンドによる変更は `/rewind` で元に戻せない」の解説の「追跡対象外」
   - 現行仕様: Claudeが編集ツールで一度でも編集したファイルは、その後のBashによる変更も `/rewind` で戻る。Bashだけが変更したファイルは追跡されない。100スナップショットと約30日（`cleanupPeriodDays`）は現行どおり
   - 根拠: https://code.claude.com/docs/en/checkpointing
4. feature-044（修正）
   - 古い点: 設問文と解説の「Routines」という旧称
   - 現行仕様: 「cloud scheduled tasks, formerly routines」。「ヘッドレスモード」も公式は「Run Claude Code programmatically / non-interactive mode（`claude -p`）」。内容自体は有効
   - 根拠: https://code.claude.com/docs/en/routines 、https://code.claude.com/docs/en/headless
5. feature-037（修正・解説のみ）
   - 古い点: 解説の「`skills` と `mcpServers` はチームメイトとして実行される際には適用されません」
   - 現行仕様: `skills` は表示モードを問わず適用されない。`mcpServers` は split-pane チームメイトには適用され in-process では無視される。本文は in-process では追加指示、split-pane ではデフォルトのシステムプロンプトの代わりに使われる。正解選択肢は in-process について正しい
   - 根拠: https://code.claude.com/docs/en/agent-teams
6. feature-068（修正・軽微）
   - 古い点: 解説の「`/` の一覧に `/mcp__サーバー名__プロンプト名` という形式で表示される」
   - 現行仕様: 一覧では `/servername:promptname (MCP)` と表示。`/mcp__servername__promptname` と入力しても実行できる
   - 根拠: https://code.claude.com/docs/en/mcp
7. feature-038（保留）
   - 古い点: 優先順位「local > project > user > plugin > claude.ai connectors」に例外が追加
   - 現行仕様: `claude -p`、Agent SDK、VS Code では connectors が plugin より上位。managed設定の `managedMcpServers` は全てより上位。「1つの定義を丸ごと使いマージしない」は正しい
   - 根拠: https://code.claude.com/docs/en/mcp
8. feature-030（保留）
   - 古い点: 正解文「サブエージェントはメインエージェントにのみ結果を報告する」が断定的
   - 現行仕様: Claudeが名前を付けて起動したサブエージェント同士は `SendMessage` で相互にメッセージを送れる。解説に「既定では」を足す程度
   - 根拠: https://code.claude.com/docs/en/agent-teams （比較表）
9. feature-071/072（保留）
   - 古い点: feature-072は `/context` でMemory filesを確認するとしている
   - 現行仕様: 公式の手順は `/context all` でMemory filesの一覧を確認。解説に `/context all` を併記すれば足りる。feature-071は現行どおりで指摘なし
   - 根拠: https://code.claude.com/docs/en/memory

指摘なし（照合済み）: 008, 012〜029（030を除く）、031〜036、039〜043、046〜051、053、055、056、058〜064、069、070、073〜082。確認した値の例: フックハンドラ型5種、`permissionDecision` 4値、MCP出力上限（警告10,000・既定上限25,000トークン）、インポート最大4ホップ、スキル再添付（5,000/25,000トークン）。

## 4. harness-design（74問・指摘4項目）

検査範囲: harness-001〜074の全問。読んだ公式URL: memory、sub-agents、skills、hooks、settings、managed-settings、permissions、permission-modes、output-styles、agent-teams、plugins/components、plugins-reference、changelog（https://code.claude.com/docs/en/ 配下）、https://www.anthropic.com/engineering/claude-code-auto-mode 。changelogは2.1.285（2026-09-29）〜2.1.351を約90万文字目まで確認。

指摘一覧:

1. harness-023（修正）
   - 古い点: 正解「ユーザーレベルのルールが先に読み込まれ、プロジェクトレベルのルールの方が優先度が高い」と解説の「giving project rules higher priority」
   - 現行仕様: 「Claude Code loads user-level rules before project rules, so a project rule appears later in Claude's context than a user rule. Neither set overrides the other: if a user rule and a project rule conflict, Claude may follow either one, so keep the two consistent.」読み込み順は正しいが、プロジェクト側が優先される保証はない
   - 根拠: https://code.claude.com/docs/en/memory （Organize rules with .claude/rules/）
2. harness-060（修正・解説の一文のみ）
   - 古い点: 解説の「ユーザーレベルのルールはプロジェクトルールより先に読み込まれるためプロジェクト側が優先されます」（#1と同根）
   - 現行仕様: 同上。設問の推奨設計（200行・スキル・`paths`付きrules・managed `claudeMd`）自体は公式と整合
   - 根拠: https://code.claude.com/docs/en/memory
3. harness-064（修正・解説のみ。正解は有効）
   - 古い点: 解説の「通信経路はメインエージェントとの1対1のみで、調整はメインエージェントが担います」
   - 現行仕様: 「Subagents that Claude named when it spawned them can also message each other」（SendMessage）。チームは teammates が直接メッセージし共有タスクリストを持つ。agent teamsは実験的機能で既定無効（`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`）という点は現行どおり。「サブエージェント同士が通信する必要が出たら移行」という目安もそのままでは不正確
   - 根拠: https://code.claude.com/docs/en/agent-teams （Compare with subagents）
4. harness-058（保留）
   - 古い可能性: 設問の前提「`default` モードで起動した」。現行の組み込み既定はターミナルとVS Codeで auto（v2.1.283以降）。解説の「v2.1.142以降」という版数と英語引用「Claude Code then uses the built-in default rather than a `defaultMode` from `~/.claude/settings.json`」は現行ドキュメントで確認できなかった。プロジェクトの `auto` が無視された場合にユーザー設定へ落ちるかも明記が見つからない
   - 根拠: https://code.claude.com/docs/en/permission-modes 、https://code.claude.com/docs/en/settings （A value you set is ignored）
   - 推奨: 一次情報で再確認できなければ、引用文と版数を削除し前提を弱める

指摘なし（照合済み）: memory関連（200行目安・4 hop・`claudeMd`・`claudeMdExcludes`・auto memoryの25KB等）、skills関連、subagents関連（ネスト既定3階層・優先順位・`permissionMode`無視条件等）、hooks関連、settings/permissions関連（評価順 deny > ask > allow）、managed-settings.jsonのパス、出力スタイル、`${CLAUDE_PLUGIN_ROOT}`、auto mode記事との整合（harness-055〜057）。9/29以降のchangelogで本領域の事実に反する変更は上記以外に見つからなかった（2.1.347の `CLAUDE_CONFIG_DIR` 変更等は本問題集の出題と無関係）。

## 5. prompt-design（79問・指摘4項目。初版3＋補完1）

検査範囲: prompt-001〜080の全79問（欠番あり）。読んだ公式URL: changelog、memory、best-practices、skills、sub-agents、goal、checkpointing、interactive-mode、context-window、agent-teams、output-styles、common-workflows、costs、permission-modes、cli-reference、headless（https://code.claude.com/docs/en/ 配下）、https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents 。changelogは2.1.339〜2.1.351のみ（2.1.342〜344欠落）。

指摘一覧:

1. prompt-059（修正）
   - 古い点: 「Exploreはメイン会話のモデルを継承するが、Claude API利用時はOpusを上限としてキャップされる」。解説の「Claude API利用時」も同様
   - 現行仕様: Exploreは親会話のモデルを継承。例外は親がFableの場合のみで、Claude subscription・Anthropic Console・`ANTHROPIC_BASE_URL` のLLMゲートウェイ経由ではOpusで動く。Bedrock、Google Cloud Agent Platform、Foundry、Claude Platform on AWS、Claude apps gatewayではFableのまま。公式は「flat Opus cap ではない」と明示。上書きは `Explore` という名前のカスタムサブエージェント定義で行い、`CLAUDE_CODE_SUBAGENT_MODEL` だけでは変わらず `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` も必要。2.1.349 では workspace trust のないセッションはリポジトリ側の `Explore` 定義を無視
   - 根拠: https://code.claude.com/docs/en/sub-agents （Explore節）、changelog 2.1.349
   - 推奨: 選択肢の再設計が必要。削除より修正
2. prompt-067（修正・軽微）
   - 古い点: 「`/context` を実行しMemory filesの一覧に出ているか確認する」
   - 現行仕様: memoryページとbest-practicesは読み込み確認に `/context all` を案内。context-windowページでは `/context` はカテゴリ別内訳で、ファイル単位の一覧は `/context all`。`/context` 単体でMemory files一覧が出るかは公式から確認できなかった
   - 根拠: https://code.claude.com/docs/en/memory （Troubleshoot）、https://code.claude.com/docs/en/context-window
3. prompt-079（保留）
   - 古い点: 「Bashコマンドによるファイル変更はチェックポイントに記録されない」という断定
   - 現行仕様: 編集ツールで一度編集したファイルは、その後のBash変更も `/rewind` で戻せる。Bashだけが触れたファイルは追跡されない。解説の「rm・mv・cp経由は捕捉されません」はこの文脈ではほぼ正しい
   - 根拠: https://code.claude.com/docs/en/checkpointing

参考（指摘件数に含めない・出典記述が現行ページで見つからない問題。事実の誤りは未確認）: prompt-050（失敗パターン名「infinite exploration」等）、prompt-052（「Explore, then plan, then code」と省略目安）、prompt-072（「Scope the task」の例）、prompt-076（「Would removing this cause Claude to make mistakes?」）。best-practicesページが再構成されたため。概念は他の公式ページと矛盾しない。保留。

指摘なし（照合済み）: CLAUDE.md・メモリ関連、スキル・出力スタイル・サブエージェント関連、`/goal`・`/btw`・`/rewind` 等のセッション操作関連。changelog 2.1.339〜2.1.351で本領域に影響する破壊的変更は見つからなかった。

## 6. recent-features（61問・指摘8項目。初版7＋補完1）

検査範囲: recent-features.json 全61問（updatePolicy=replace、nextIdSeq=87）。読んだ公式URL: changelog、fast-mode、model-config、permission-modes、cross-session-messaging、artifacts、sandboxing、sandbox-reference、settings-reference、hooks、tools-reference、commands、cli-reference、sub-agents、agent-teams、plugin-marketplaces、plugins/marketplace-reference、self-hosted-environments、channels、scheduled-tasks、skills、memory、vs-code、vs-code-guide、code-review-local、claude-code-on-the-web（https://code.claude.com/docs/en/ 配下）。settings-referenceは後半未読。

指摘一覧:

1. recent-079（修正）
   - 古い点: 設問「現行の Opus 5.5・Sonnet 5.5・Fable 5.1」と解説「`fable` が Fable 5.1 に対応」
   - 現行仕様: 現行は Fable 5.2（要 v2.1.321 以上）。`fable` エイリアスは Claude apps gateway セッションでは Fable 5、それ以外では Fable 5.2 に解決。`claude-fable-5-1` は有効IDだが現行ではない
   - 根拠: https://code.claude.com/docs/en/model-config
2. recent-001（修正・解説）
   - 古い点: 解説の「Fast Mode は Opus 5.5・Opus 5・Opus 4.8 で利用でき」
   - 現行仕様: Opus 4.8 の Fast mode は 2026-10-30 に非推奨、2026-11-30 に削除され、有効なままだとAPIが拒否する。現行対応は Fable 5.2・Opus 5.5・Opus 5（Opus 5はresearch preview）。正答は現行どおり
   - 根拠: https://code.claude.com/docs/en/fast-mode
3. recent-048（修正・解説）
   - 古い点: 解説の料金「Opus 5 / Opus 4.8 で入力$10・出力$50、Opus 5.5は入力$8・出力$40」
   - 現行仕様: Opus 4.8 のFast modeは削除済み。現行料金は Fable 5.2 が $16/$80、Opus 5.5 が $8/$40、Opus 5 が $10/$50（入力/出力、per MTok）。正答（最初のトークンからusage creditsで課金）は現行どおり
   - 根拠: https://code.claude.com/docs/en/fast-mode
4. recent-052（修正・数値要確認）
   - 古い点: 解説の「同時実行数の上限（既定20）」
   - 現行仕様: changelog v2.1.349（2026-12-16）に、同時実行サブエージェントの既定上限を20から64に変更（メモリ4GB以下は32）とある。sub-agentsページには「at least 20 … can run at once」とあり数値が完全には揃っていない。「総数の上限なし」「深さ既定3層」は現行どおり
   - 根拠: https://code.claude.com/docs/en/changelog （v2.1.349）、https://code.claude.com/docs/en/sub-agents
5. recent-073（修正・軽微）
   - 古い点: 解説の「`--allowedTools` などで明示的に名指ししない限り取り除く」
   - 現行仕様: cli-referenceは「To keep a removed tool, name it individually in `--tools`」。復活させるフラグは `--tools`。「`bypassPermissions` を拒否」は一致
   - 根拠: https://code.claude.com/docs/en/cli-reference （`--restricted`、v2.1.248以降）
6. recent-029（保留）
   - 古い可能性: 設問は「確認ダイアログの代わりに即拒否」という対比が前提
   - 現行仕様: changelog v2.1.349に「許可外サイトへのコマンドは即失敗し、ターン後にカードで尋ねる」とある。一方sandbox-referenceはManual/`acceptEdits`で「You're asked」のまま。`strictAllowlist` のスコープと拒否挙動は現行どおりで、正答は有効
   - 根拠: https://code.claude.com/docs/en/changelog 、https://code.claude.com/docs/en/sandbox-reference 、https://code.claude.com/docs/en/settings-reference
7. recent-013（保留または軽微修正）
   - 古い点: 設問・解説の「Routines（`/schedule`）」
   - 現行仕様: 「cloud scheduled task」に改称（`/routines` は別名で存続）。内容（`/loop` は最小1分でローカルアクセス可、クラウドはfresh cloneで最小1時間）は現行どおり
   - 根拠: https://code.claude.com/docs/en/scheduled-tasks 、https://code.claude.com/docs/en/commands

参考: agent teams（今もexperimental）、channels（今もresearch preview）、self-hosted environments（今もpublic beta）は、直近の機能として扱われなくなった事実を示す公式記述が見つからず、陳腐化としては指摘しなかった。

指摘なし（照合済み）: recent-006, 008, 014〜016, 019, 023, 026, 027, 030, 032, 034, 036, 040, 041, 044, 047, 049〜051, 053〜058, 061〜071, 076〜078, 080〜086 ほか（詳細は各サブエージェント結果。上記以外で矛盾は見つからなかった）。

## 7. security-permissions（82問・指摘11項目。初版6＋補完5）

検査範囲: security-001〜082の全問。読んだ公式URL: changelog、permissions、permission-modes、sandboxing、sandbox-reference、sandbox-setup、sandbox-admin-config、sandbox-troubleshooting、sandbox-environments、hooks、security、settings、managed-settings、model-config、settings-reference、auto-mode-config等（https://code.claude.com/docs/en/ 配下）、https://www.anthropic.com/engineering/claude-code-auto-mode 。changelogは2.1.339〜2.1.351のみ。

指摘一覧:

1. security-081（修正）
   - 古い点: 正解「PermissionRequestはトップレベルのdecisionオブジェクト（allow/deny/ask）で判断を返す」。解説も「hookSpecificOutputではなくトップレベルのdecision」「allow・askを含む3値」
   - 現行仕様: PermissionRequestの出力は `hookSpecificOutput.decision.behavior` の形で、値は `allow` と `deny` の2値。askはない。`updatedInput`、`message`、`interrupt` を付けられる。終了コード2が判断として読まれない点は問題文と一致。PreToolUse側の `permissionDecision` は `allow/deny/ask/defer` の4値
   - 根拠: https://code.claude.com/docs/en/hooks （PermissionRequest decision control）
2. security-061（削除候補）
   - 古い点: Ctrl+Eでコマンドの説明とLow/Med/Highのリスクラベルを出す機能と、`~/.claude.json` の `permissionExplainerEnabled` で無効化する説明
   - 現行仕様: v2.1.257で `permissionExplainerEnabled` とCtrl+Eの説明機能がセットで削除。設定しても効果がない
   - 根拠: https://code.claude.com/docs/en/settings-reference#permissionexplainerenabled
3. security-066（修正）
   - 古い点: 「Pro・Max・Teamプランの新規セッションの組み込み既定はauto」。解説に「Enterprise／Console APIキー／Bedrock等では既定が `default`」という例外
   - 現行仕様: v2.1.283以降、autoは全プラン・全プロバイダーの対話ターミナルとVS Codeセッションで組み込み既定。`claude -p`、Agent SDK、`disableAutoMode: "disable"` は `default` から始まる。最小バージョン（macOS/Linux/WSLはv2.1.228、ネイティブWindowsはv2.1.233）は一致
   - 根拠: https://code.claude.com/docs/en/permission-modes （Starting mode）、https://code.claude.com/docs/en/glossary#auto-mode 、https://code.claude.com/docs/en/security
4. security-054（修正）
   - 古い点: 正解「`~/.aws/credentials` や `~/.ssh/` も含め全体の読み取りがデフォルトで許可されている」。解説「認証情報ファイルは既定で読めたまま」
   - 現行仕様: v2.1.341以降、サンドボックスは主要な認証情報の場所を既定で隠す（`~/.ssh`、`~/.aws`、`~/.config/gcloud`、`~/.azure`、`~/.okta`、`~/.vault-token`、`~/.gnupg` 等）。`~/.npmrc`、`~/.kube/config`、GitHub CLI、Docker、環境変数、Keychainは読めたまま。戻すには `allowRead`、全体を切るには `sandbox.credentials.preset: "none"`
   - 根拠: https://code.claude.com/docs/en/sandbox-reference#credentials-hidden-by-default 、https://code.claude.com/docs/en/sandbox-setup
5. security-024（修正・軽微）
   - 古い点: 解説が「`mkdir`・`touch`・`mv`・`cp` などを自動承認」としている
   - 現行仕様: changelog 2.1.340でacceptEditsモードは `mv` の前に毎回確認するよう変更。ヘッドレス・バックグラウンド・スケジュール実行では `Bash(mv *)` 等のallowルールが必要。一方permission-modesの記述は自動承認対象に `mv` を含めており、changelogとpermission-modesのどちらを正とするか要確認
   - 根拠: https://code.claude.com/docs/en/changelog （2.1.340）、https://code.claude.com/docs/en/permission-modes
6. security-074（修正・軽微）
   - 古い点: 正解「組み込みの読み取り専用コマンドは、ask/denyがなければどのモードでも確認なしに実行される」
   - 現行仕様: autoモードではこれらも分類器のレビューを待つことがある。Manualモードでも、作業ディレクトリ外のパス、引数が解析できない場合、未クォートのglob、別リポジトリへの `cd` 付きgit等では確認が出る
   - 根拠: https://code.claude.com/docs/en/permissions#read-only-commands

指摘なし（照合済み）: ルール評価順（005/075）、`:*` 記法（022）、`Tool(param:value)`（038）、Cd（062）、Agent（063）、シンボリックリンク（064）、WebFetchワイルドカード（065）、ラッパー（070/080）、複合コマンドの5ルール上限（056）、hook終了コード（058/078）、保護パス（059/068）、dontAsk例外（060）、Shift+Tab循環（073）、保存先（079）、ベア名deny（076）、`/path` アンカー（077）、トラスト（071）、`availableModels`（025/033）、サンドボックス設定群、auto modeの3回連続/20回合計の拒否（050）等。

## 8. slash-commands（76問・指摘9項目）

検査範囲: slash-001〜076の全76問。読んだ公式URL: commands（全コマンド表を通読）、skills、checkpointing、model-config（先頭10万字）、output-styles、mcp（先頭10万字）、fast-mode、interactive-mode（/btw節）、sessions、headless、changelog（https://code.claude.com/docs/en/ 配下）。changelogは2.1.351〜2.1.271（2026-09-14）を連続確認（2.1.342〜344欠落）、さらに2.1.136まで遡り問題文記載の版番号を個別照合。

指摘一覧:

1. slash-041 `/effort`（修正）
   - 古い点: ①「`low`・`medium`・`high`・`xhigh`・`max`・`ultracode` のいずれか」とeffortレベル扱い ②「`auto` でモデルのデフォルトに戻る」 ③「設定は生成中の応答を待たず即座に反映」
   - 現行仕様: 構文は `/effort [level|auto|status|ultracode [on|off]]`。`ultracode` はeffortレベルではなく独立トグル（`/effort ultracode [on|off]` またはTab）で、どのeffortレベルでも有効。`effortLevel` 設定や `CLAUDE_CODE_EFFORT_LEVEL` には指定できず、永続化されるのは `ultracode` キー。`auto` はそのモデルの保存済みレベルをクリアする。作業中に実行した場合は次のメッセージから適用。`max` は `CLAUDE_CODE_EFFORT_LEVEL` 設定がない限りセッション限定。`/effort status` が使える。`on|off` 引数は v2.1.284 以降
   - 根拠: https://code.claude.com/docs/en/commands 、https://code.claude.com/docs/en/model-config 、changelog 2.1.284（2026-09-28）、2.1.312（2026-10-27）
2. slash-014 `/resume` の解説（修正）
   - 古い点: 「実行中のバックグラウンドセッションはここからは再開できません（`claude agents` からアタッチするか停止してください）」
   - 現行仕様: v2.1.285（2026-09-29）以降、実行中のバックグラウンドセッションを `/resume`（ピッカー・ID・名前のどれでも）で選ぶとそのセッションが開き、現在の会話はバックグラウンドへ移る。ピッカーでの `bg` 表示（v2.1.144〜）は現行どおり
   - 根拠: https://code.claude.com/docs/en/commands 、https://code.claude.com/docs/en/sessions 、changelog 2.1.285
3. slash-035 MCPの `cached` ステータス（修正）
   - 古い点: 解説の「すべてのサーバーを起動時に接続させたい場合は `MCP_DISCOVERY_CACHE=0`（`1` ではない）」はキャッシュが既定オンだった時代の前提。誤答D「`MCP_DISCOVERY_CACHE` を明示的に `1` に設定しない限り発生しない特殊な状態」は現行ではほぼ正しく、誤答として成立しない
   - 現行仕様: ディスカバリキャッシュは既定オフで、段階展開で有効になったアカウントのみオン。`MCP_DISCOVERY_CACHE=1` でオン、`0` でrolloutからオプトアウト。v2.1.238より前は既定オン。`cached` ステータスは v2.1.221 以降。正解B（最初のメッセージからツール利用可、接続は初回呼び出し時）は正しい
   - 根拠: https://code.claude.com/docs/en/mcp （The `cached` status and `MCP_DISCOVERY_CACHE`）
4. slash-052 非対話 `/effort` の `Not applied`（保留・削除候補）
   - 古い点: 正解Aは「モデルのデフォルトeffortを固定するホールドが効いている間は `Not applied` と報告される」という前提。changelog 2.1.280（2026-09-22）に「Opus 4.7, Opus 4.8 and Fable 5 が `-p` や Agent SDK で launch-default effort を保持するのをやめた」とあり、ホールドが廃止された可能性が高い
   - 現行仕様: 公式は「`-p` で `/effort` にレベルを渡すとそのセッションのみ適用（v2.1.205以降）」としか書かず、「Not applied」という語は読んだ公式ドキュメントのどこにもなかった
   - 根拠: https://code.claude.com/docs/en/model-config 、https://code.claude.com/docs/en/headless 、changelog 2.1.280
   - 推奨: 一次情報で当該文言を再確認できなければ正解を差し替えるか削除
5. slash-017 `/rewind` の解説（修正・軽微）
   - 古い点: 「rmやmvのようなbashコマンドによるファイル変更は追跡対象外のため取り消せない」という一律の説明
   - 現行仕様: 編集ツールで一度でも編集したファイルは、その後のBashによる変更も取り消される。Bashだけが変更したファイルは追跡されない。メニュー項目名は「Summarize from here」「Summarize up to here」「Never mind」。正解D（bashの副作用を取り消す）が正しくない選択肢である点は変わらない
   - 根拠: https://code.claude.com/docs/en/checkpointing
6. slash-074 `/subtask` の解説（修正・軽微）
   - 古い点: 解説冒頭の構文 `/subtask [name] <prompt>`
   - 現行仕様: 公式は `/subtask <task>`。`[name]` 引数は公式で確認できない。forked subagent（会話全体を継承するバックグラウンドサブエージェント）を起動し結果は会話に戻る。agent view無効時は `/subtask` は使えず `/fork` がforked subagentを起動（解説と整合）
   - 根拠: https://code.claude.com/docs/en/commands
7. slash-040 `/tasks`（保留・軽微）
   - 古い点: 問題文は「実行中のシェルやサブエージェント（完了したサブエージェントも含む）」のみ
   - 現行仕様: v2.1.329から、セッションの定期タスク・`/loop` のウェイクアップ・goal・forkも `/tasks` に載る。v2.1.285でシステム自動作業は「System tasks」行にまとまった。記述は誤りではなく不完全
   - 根拠: changelog 2.1.329（2026-11-19）、2.1.285
8. slash-009 / slash-030 / slash-021 `/usage`（保留・軽微）
   - 古い点: 「Pro・Max・Team・Enterpriseプランでは…内訳」にUltraプランが含まれていない
   - 現行仕様: 現行は「Pro, Max, Ultra, Team, or Enterprise」。`/stats` は「Stats タブで開く」エイリアス。事実誤りではなく不足
   - 根拠: https://code.claude.com/docs/en/commands
9. slash-066 `disableSkillShellExecution` の解説（保留・軽微）
   - 古い点: 解説の対象列挙「user・project・plugin・additional-directory」に `synced`（claude.ai同期）がない
   - 現行仕様: 対象は「user, project, plugin, synced, or additional-directory」由来。bundled/managedは対象外（解説どおり）
   - 根拠: https://code.claude.com/docs/en/skills

指摘なし（照合済み）: slash-001〜013、015、016、018〜034、036〜039、042〜051、053、056〜073、075、076（版数を含む問題はchangelogでも個別照合: slash-031、049、058、071、069、056、060、054、057、003、039、043、047、048、050、051）。

## 9. token-efficiency（80問・指摘11項目。初版10＋補完1）

検査範囲: token-001〜080の全80問。読んだ公式URL: costs、prompt-caching、model-config、mcp、context-window、fast-mode、commands、sessions、skills、agent-teams、routines、statusline、env-vars（https://code.claude.com/docs/en/ 配下）、https://platform.claude.com/docs/en/build-with-claude/prompt-caching 。changelogは2.1.339〜2.1.351のみ。モデル既定の変更（v2.1.280: `opus`/`default` が Opus 5.5、v2.1.284: `sonnet` が Sonnet 5.5、v2.1.288: `/autocompact` の保存先変更）は機能ページの注記から確認。

指摘一覧:

1. token-005（修正。削除候補を併記）
   - 古い点: 「日常的なデフォルトはSonnet」とする正解と解説
   - 現行仕様: 公式は「Start with Opus for most coding and other complex, multi-step work, and switch to Sonnet … for lighter, well-scoped tasks」。Pro/Max/Ultra/Team/Enterprise/APIの `default` は Opus 5.5（v2.1.280以降。以前はPro/Team StandardでSonnet 5）
   - 根拠: https://code.claude.com/docs/en/costs 、https://code.claude.com/docs/en/model-config
   - 推奨: 「軽量でスコープの明確なタスクに向くのはどれか」に組み替えるか、削除して差し替え
2. token-079（修正）
   - 古い点: 正解「同じモデルでもeffortレベルごとにキャッシュが分かれ、切替で全履歴をキャッシュなしで再読込」と解説「effortはキャッシュキーの一部」
   - 現行仕様: APIキーまたはClaudeサブスクで Fable 5.1以降、Opus 5.5、Sonnet 5.5、Haiku 5.5 では、effort変更でキャッシュが維持され確認ダイアログも出ない。従来挙動（キャッシュ無効化）は「on most models」、およびBedrock、Google Cloud Agent Platform、Claude apps gateway、`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` 設定時、HIPAA構成時
   - 根拠: https://code.claude.com/docs/en/prompt-caching （Changing effort level）、changelog v2.1.347
3. token-060（修正・解説のみ）
   - 古い点: 解説の「以降のオン・オフ切り替えや標準速度への自動フォールバックはキャッシュを維持します」
   - 現行仕様: fast modeと標準速度は別キャッシュ。初回有効化では会話全体がfast mode料金のキャッシュ書き込みとして課金され、後続の切替でも再課金される（自動フォールバックと復帰も切替として数える）。「リクエストヘッダー」という説明は現行ページに文言が見当たらない。正解の方向（早く有効化するほど安い）は妥当
   - 根拠: https://code.claude.com/docs/en/prompt-caching （Turning on fast mode）、https://code.claude.com/docs/en/fast-mode
4. token-066 と token-071（修正）
   - 古い点: token-066の正解「ユーザー設定の `autoCompactWindow` に保存」、token-071の解説も同様
   - 現行仕様: v2.1.288以降、`/autocompact 500k` は現在のモデルの `modelSettings` に保存。全モデル共通の最上位 `autoCompactWindow` に保存するのはv2.1.288より前の挙動。`autoCompactWindow` はモデル別設定が無い場合の共通設定として残る。値の範囲は「100K以上（モデルのコンテキストウィンドウで頭打ち）」が正確
   - 根拠: https://code.claude.com/docs/en/model-config （Set the auto-compact window）
5. token-080（修正）
   - 古い点: `CLAUDE_CODE_MAX_CONTEXT_TOKENS` の3ケース目「`claude-` で始まる、または解決できる場合は DISABLE_COMPACT 併用時のみ有効」
   - 現行仕様: 未認識かつ `[1m]` なしのIDは変数が単独で適用。未認識かつ `[1m]` ありのIDは `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` の併用が必要。認識済みIDだけがDISABLE_COMPACT併用で有効。「`claude-` で始まる」は判定条件ではなく、`claude-sonnet-latest` のような未認識IDはv2.1.324以降単独で適用
   - 根拠: https://code.claude.com/docs/en/model-config （Which IDs `CLAUDE_CODE_MAX_CONTEXT_TOKENS` applies to）
6. token-008（修正。削除候補を併記）
   - 古い点: 正解「`claude --resume` のための過去会話を要約するバックグラウンドジョブ」と解説「通常は1セッションあたり$0.04未満」
   - 現行仕様: costsページのBackground token usageは session recap、idle compaction、prompt suggestions を挙げる。`--resume` 用の要約ジョブも$0.04の数値も現行ページにない
   - 根拠: https://code.claude.com/docs/en/costs （Background token usage）
   - 推奨: 正解を session recap や idle compaction に差し替え
7. token-041 / token-042（修正・軽微）
   - 古い点: 出題と選択肢が「Routines」を前提
   - 現行仕様: 現行ページの題名は「Automate work with scheduled tasks」。「cloud scheduled task, formerly a routine」。URLは `/routines` が残る。機能の中身は変わっておらず問題の成否は変わらない
   - 根拠: https://code.claude.com/docs/en/routines
8. token-051（修正・軽微）
   - 古い点: 解説の「Sonnetは約1,024トークンなど」
   - 現行仕様: 最小キャッシュ可能トークン数は Sonnet 5.5 / Opus 5.5 / Haiku 5.5 / Fable 5.x が512、Sonnet 5 / Sonnet 4.6 / Opus 4.8 が1,024、Opus 4.7 が2,048、Opus 4.6 / 4.5 / Haiku 4.5 が4,096。「満たない場合はエラーにならず通常処理」は現行どおり
   - 根拠: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
9. token-064（修正・軽微）
   - 古い点: 「キャッシュ読み取りは標準入力の約10%」
   - 現行仕様: 基本は0.1倍だが、Fable 5.1/5.2 は0.025倍、Opus 5.5 / Sonnet 5.5 は0.05倍
   - 根拠: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
10. token-043（保留）
    - 古い点: 誤りではないが追加の閾値がある
    - 現行仕様: Bashは30,000文字、MCPは既定25,000トークンで正解は成立。加えて `anthropic/maxResultSizeChars` を宣言しないMCPツールの成功した画像なしテキスト結果は50,000文字超でファイル保存される
    - 根拠: https://code.claude.com/docs/en/mcp （MCP output limits and warnings）

指摘なし（照合済み）: token-001〜004、006、007、009〜038（005、008を除く）、040、052〜054、056〜058、061〜063、065、067〜078。TTL関連（021/022/029/078）は一致。新設の `promptCacheTtl` / `CLAUDE_CODE_PROMPT_CACHE_TTL` / `subagentPromptCacheTtl` に触れていないのは出題不足であり誤りではない。

## 10. 未確認事項（初版。公式で確認できなかったもの。指摘件数には含めない。補完で判定が変わったものは第12節を正とする）

### 全領域共通
- 2026-09-29〜12-06 のchangelog本文は、harness-designとslash-commands以外では未読（第1節）。この期間の改名・廃止が現行ページに反映されていない場合は未検出

### basic-operations
- basic-038: `subagentStatusLine`（行ごとの `{"id","content"}` JSON）が現行のstatuslineページとコマンド系ページに記載なし。WebSearch要約は「Removed the subagentStatusLine setting」と述べるが、一次情報で版と日付を特定できなかった。削除の可能性が高く、changelog全文での確認を強く推奨（保留）
- basic-032: 「Resume from summary」は現行docsでは `precomputeCompactionEnabled` による保存済みバックグラウンド要約から継続する別ダイアログとして説明されている。問題の「`/compact` を即座に実行」「約1時間・10万トークン」「最近のファイル最大5件」は公式で確認できなかった
- basic-059（v2.1.186）、basic-062（v2.1.217）、basic-072（v2.1.212等・`/subtask` の分離）: 版番号が未確認。挙動は現行docsと一致
- basic-067: 「直近100件のユニークプロンプト」の数値。basic-076: 「コンパクション後も以前のメッセージがスクロールバックに残る」記述。basic-060: `--settings` とmanaged settingsの読み込み。basic-069: プロンプトサジェストがオフになる全条件。basic-055: Ctrl+X Ctrl+K は確認済みだが v2.1.347〜349 で `Ctrl+X O` / `Ctrl+X Y` が追加されており将来の混同に注意

### feature-usage
- feature-057: `dangerouslyDisableSandbox` というパラメータ名は取得ページに記述がなく未確認（概念と `sandbox.allowUnsandboxedCommands: false` は一致）。解説の「デフォルトモード」は現行では「Manual permission mode」表記が主
- feature-016 / 066: PostToolUseのexit code 2の節は取得範囲外。hooksページ冒頭の記述とは矛盾しない
- feature-041〜043: GitHub Action と Agent SDK の記述は現行と一致

### harness-design
- harness-046〜054: Anthropic Engineering Blog記事の引用に基づく設問で、記事は今回取得していない
- harness-059: 解説の「`/doctor` で一覧できる」（現行は `claude doctor` のCLIコマンドのみ確認）と、`allowManagedMcpServersOnly` が不正値のとき安全側に倒れるという記述
- harness-017 / 018 / 029 / 036 / 037: 引用文言そのものは未照合。harness-035: `disallowedTools` と `tools` の適用順は未照合。harness-072: PostToolUse / PreCompact周辺の記述は未照合。harness-001〜008 等の基本概念の周辺記述も個別引用までは未照合

### prompt-design
- prompt-050 / 052 / 072 / 076（および073の「correcting over and over」の名称）: 出典の言い回しが現行best-practicesに見つからない（第5節の参考）
- prompt-041 / 042: Anthropic Academyのコース名・内容（Academyページ未取得）。prompt-043 / 044: 「手順ではなく目標」「重複なく分割」の公式文言を特定できず。prompt-045: 「lost in the middle」対策はClaude Code公式ページに記述を確認できず
- prompt-063: `--allowed-tools` というハイフン表記（公式は `--allowedTools`）。prompt-048: `AskUserQuestion` による仕様インタビュー（ツール名はbest-practicesに明記なし）
- prompt-001〜016 ほか: 一般的な協働作法で公式と矛盾はないが、一部は個別の一次文言まで照合していない

### recent-features
- recent-074: 「`/permissions` の Auto mode タブ（v2.1.246）」を直接示す公式記述なし。recent-075: `modelPicker` を v2.1.243 追加とするが settings-reference は「Requires v2.1.242 or later」で1版ずれる可能性
- recent-045（v2.1.223）、recent-046（v2.1.224）、recent-050（`awsPairs` v2.1.224）: 版番号をchangelog本文で未確認
- recent-057: スコープ優先順位の `crossSessionInbound` 詳細未読。recent-059 / 060: channels-reference未取得。recent-068: 同名セッションの自動リネーム記述未確認。recent-083: 「`claude-opus-5-0` と書くとOpus 5だけ遮断」は公式に明記なし。recent-006: 「v2.1.161〜211」の版範囲未確認

### security-permissions
- security-053: root/sudoでの `--dangerously-skip-permissions` 起動拒否に対し、選択肢Cの「認識されたサンドボックス内ならチェックが自動スキップ」という例外が確認できない。security-082: `managedSourcesBehavior: "merge"`（v2.1.242以降のオプトイン）では全adminソースが合成されるため「マージされない」は常には成り立たない可能性。`policyHelper` の記述は未検証
- security-074（補足）: changelog 2.1.349の「`git status`/`diff`/`log` は最初に確認を求める。ただしautoモードを除く」の条件を読み切れていない。security-031: 2.1.349の「未許可ホストへの接続は即失敗しターン後にカードで尋ねる」挙動との整合が未確認。security-035: ファイルをmaskする場合は挙動が異なる。security-047〜049, 051 / 041: 分類器の入力仕様や「組み込みの安全性チェックが終了する」警告（2.1.339）の置き換え先を未確認
- security-055: 「サブディレクトリからはディレクトリ単位で保存」はsecurityページと一致するが、permissionsページは「gitリポジトリではルート単位で保存」と書いており公式同士で食い違う。security-071の解説（リポジトリルート単位）とも整合しない。どちらを正とするか判断が必要

### slash-commands
- slash-043: 解説の「v2.1.73で非推奨・v2.1.91で削除」（`/output-style` の履歴は未確認。changelog v2.1.269は「Added」表記で問題の「復活」と異なる）。slash-055: 「v2.1.212より前は質問必須」の対比は公式で確認できず。slash-051: 名前の200文字制限・制御文字置換が v2.1.221以降という点の版数。slash-054: 「v2.1.161〜211」の起点
- slash-061: サブエージェントへのプリロード対象から除外。slash-065: `!` は行頭または空白直後のみ認識。slash-070: `allowed-tools` は利用可能なツールを制限しない。slash-072: `.claude/settings.local.json` へ保存。slash-042: `autoCompactWindow` の保存先キー名（model-config該当節は取得範囲外）。slash-032 / 036: mcp.mdは後半未読

### token-efficiency
- token-055: 「Resume from summary」系の3択、「Resume full session as-is」、「1時間以上・10万トークン超」の閾値が現行sessionsページで確認できず。現行の「Resume this conversation?」ダイアログはResume / Start a new conversation。古い仕様の可能性があり削除候補として要確認
- token-039: 「Anthropic APIおよびLLMゲートウェイ配下のセッションにのみ届く」というスコープ記述が未確認。token-033: Team/Enterpriseのシート割り当てと5時間・週次ウィンドウはHelp Center側の記述で未確認。token-034: effort `low` の推奨場面の該当文が見つからず
- token-044 / 045 / 046〜050 / 059: Anthropic Engineering Blog由来または一般論。60%介入目安（token-045）は公式docsに見当たらない

## 11. 反映方針と件数（確定版）

- 修正: 62項目（basic 13 / feature 11 / harness 3 / prompt 4 / recent 7 / security 8 / slash 5 / token 11）。うち basic-043、token-005、token-008 は削除候補を併記（修正で成立させることを優先）
- 削除候補: 2項目（security-061、basic-038）。いずれも当該機能が公式changelogで削除済みで、現行仕様で成立する形に直せない
- 保留: 8項目（harness-058 / recent-029 / security-024・072 / slash-009系・040・052・066）。未確認のままのものは変更しない
- 指摘項目の合計: 72（初版60＋補完で新規12）
- 追加（add）候補: stale では検討対象外。recent-features の入れ替えは第13節で扱う
- 「正解が複数成立する」「正解が誤りになる」ものは、選択肢・正解・解説が一意に正しくなるよう直す。解説内の他ID参照は壊さない

## 12. 補完（2026-12-17 再開）で変わった点

初版で changelog を全文照合できていなかった6領域を再照合した結果。件数は「指摘項目」単位。

### 12.1 件数の変化

| 領域 | 初版 | 補完後 | 増減の内訳 |
|---|---|---|---|
| basic-operations | 12 | 14 | 新規2（basic-038 削除候補、basic-032 修正）|
| feature-usage | 9 | 11 | 新規2（feature-058、feature-057）、保留3→修正3（feature-038, 030, 072）|
| prompt-design | 3 | 4 | 新規1（prompt-076）、保留→修正（prompt-079）|
| recent-features | 7 | 8 | 新規1（recent-068）、保留→修正（recent-013）。recent-029 は保留のまま |
| security-permissions | 6 | 11 | 新規5（security-053, 055, 031, 052 の修正4と、security-072 の保留1）、security-024 を修正→保留へ、security-074 を軽微→中へ格上げ |
| token-efficiency | 10 | 11 | 新規1（token-072）、保留→修正（token-043）|
| harness-design / slash-commands | 4 / 9 | 4 / 9 | 変更なし（初版で 2026-09-29 以降を連続確認済みのため再照合せず）|
| 合計 | 60 | 72 | 新規12。修正47→62、削除候補1→2、保留12→8 |

問題数: 初版の合計611は誤記。実測610（feature 82→81、prompt 78→79、recent 62→61）。

### 12.2 領域別の変更

**basic-operations**
- basic-038（削除候補・新規確定）: `subagentStatusLine` 設定が v2.1.323 で削除。statusline ページに記載なし。問題の正解の前提が消滅。根拠: changelog 2.1.323、https://code.claude.com/docs/en/statusline
- basic-032（修正・新規）: 「Resume from summary」の「/compact を即実行」「約1時間・10万トークン」「最近のファイル最大5件」が現行docsで確認できない。現行docsでは、保存済みのバックグラウンド要約（`precomputeCompactionEnabled`）から継続する別ダイアログとして説明。確認できない数値・挙動は削除し、docsに書かれた範囲だけに限定する。根拠: https://code.claude.com/docs/en/sessions
- basic-034（既出項目12を確認済みへ）: 分母は v2.1.336 から auto-compact ウィンドウ。正解の「入力側3種のトークン合計のみ」は現行の式と一致
- basic-050（任意補足）: v2.1.326 で未信頼フォルダの `--add-dir` にトラストプロンプト。正解は不変。解説への追記は任意（適用は1文追加に留める）
- 解決（指摘なし）: basic-059（v2.1.186）、062（v2.1.217）、072（v2.1.212）、055、069、076。basic-067・060 はほぼ解決（「直近100件」の数値、`--settings` の語句のみ未確認）

**feature-usage**
- feature-058（修正・新規）: 解説の「`subagentStatusLine` はプラグインが適用できるデフォルト設定の一つ」は事実でなくなった（v2.1.323で削除）。正解 `monitors/monitors.json` は有効（現行は `experimental.monitors` でも宣言可）。根拠: changelog 2.1.323、https://code.claude.com/docs/en/plugins-reference
- feature-057（修正・新規、軽微）: 解説の「デフォルトモード」は、v2.1.284 以降の対話セッションが auto で開始するため曖昧。公式表記の「Manual」へ。パラメータ名 `dangerouslyDisableSandbox` は changelog 2.1.326 で実在を確認
- feature-038（保留→修正）: connectors の優先順位の例外に加え、plugin と connectors の重複判定は名前でなくエンドポイント。根拠: https://code.claude.com/docs/en/mcp
- feature-030（保留→修正）: 名前付きサブエージェントは `SendMessage` で相互にやり取りでき、「メインにのみ報告」の断定は不正確。根拠: https://code.claude.com/docs/en/sub-agents、changelog 2.1.317
- feature-072（保留→修正）: 公式の確認手順は `/context all`。changelog 2.1.319 で素の `/context` の一覧は上位10行に短縮。根拠: https://code.claude.com/docs/en/memory
- feature-016（未確認→解決）、feature-066（既出修正を再確認）。feature-062・061・049 は未確認のまま（変更不要の見込み）

**prompt-design**
- prompt-076（修正・新規）: 引用元の「Would removing this cause Claude to make mistakes?」が現行 best-practices に見当たらず、現行基準は「コードから読み取れないことだけを書く」。誤答D「コードから導出できるか」も正しくなり、正解が複数成立する。根拠: https://code.claude.com/docs/en/best-practices、https://code.claude.com/docs/en/memory
- prompt-079（保留→修正）: 編集ツールで一度編集したファイルは、その後のBash変更も `/rewind` で戻る。戻らないのはBashだけが触ったファイルとサブエージェントの編集。根拠: https://code.claude.com/docs/en/checkpointing、changelog 2.1.309/311/326
- prompt-067（既出項目2を修正へ格上げ）: changelog 2.1.319 で素の `/context` の一覧が短縮され、確認手順は `/context all`
- prompt-063・048・073 は解消または概ね解消。prompt-050・052・072 は未確認のまま

**recent-features**
- recent-068（修正・新規）: 解説末尾の「同名セッションがあるとき `name-word-word` 形式にリネームする」は公式で裏取りできない。正答部分は確認済み。末尾の一文を削除する
- recent-001（既出項目2に追加）: 解説の「Opus向け」は、現行の fast mode が Fable 5.2・Opus 5.5・Opus 5 対象（v2.1.321）。既出の Opus 4.8 修正と同時に直す
- recent-013（保留→修正、表記のみ）: 事実は正しい。「Routines」→「cloud scheduled task（旧 Routines）」（v2.1.332）
- recent-029（保留のまま）: 正答は現行どおり。v2.1.349 で通常時の拒否挙動が「即失敗しターン後にカードで尋ねる」に変わり、解説の「確認ダイアログの代わりに」が曖昧。sandbox-reference は追随していないため変更しない
- 未確認→確認済み: recent-074（v2.1.246）、045（v2.1.223）、046・050（v2.1.224）、057、059、060、083、044・047。recent-075（modelPicker が v2.1.243 か 242 か、changelog と settings-reference の食い違い）と recent-006（「v2.1.161」の下限）は未確認のまま
- recent-052 の補足: sub-agents・env-vars ページは現在も「少なくとも20」と記載し、changelog 2.1.349 の 64/32 と未整合。具体数を避ける書き方にする

**security-permissions**
- security-053（修正・新規）: 公式は「root/sudo では起動が拒否される。非rootで起動し直す」とだけ書く。正解Cの「サンドボックス内なら自動スキップ」は公式のどこにもない
- security-074（修正・格上げ）: 確認なしで動くのは作業ディレクトリ内のパスのみ。別リポジトリでの git や作業ディレクトリ外では確認が出る（v2.1.325以降）。「どのモードでも」は不成立
- security-055（修正・新規）: 食い違いの結論は、permissions ページが現行（gitリポジトリではリポジトリルート単位、リポジトリ外では起動ディレクトリ単位、ホーム直起動はセッション限り）。解説のみ修正。security-071 の解説は現行と整合
- security-031（修正・新規、軽微）: 「承認を求める」は Manual/acceptEdits の挙動。v2.1.349 以降は即失敗しターン後にカードで尋ねる
- security-052（修正・新規、軽微）: 解説の「`docker *` を非互換と明記」は現行の文言と異なる。現行は必要な docker コマンドだけのパターンを `excludedCommands` へ
- security-024（修正→保留）: changelog 2.1.340（acceptEdits は `mv` のたびに確認）と permission-modes・security ページ（`mv` を自動承認）が食い違い、2.1.351までに取り消す記述もなく、どちらが現行か確定できない。実機確認が必要。正解Aはどちらでも成立するため、未確認のまま変更しない
- security-072（保留・新規）: managed 設定のロック下では `excludedCommands` の扱いが変わる可能性。sandbox-admin-config を未精読
- security-079（参考）: v2.1.323 で秘密らしい文字列を含むルールや git追跡下の `settings.local.json` はセッション限り。正解は不変。件数に含めない
- security-082（問題なし）: 既定の `first-wins` では正しい。`managedSourcesBehavior: "merge"` はオプトインで、解説に「既定では」を足すのが望ましい（適用する）
- security-054・066 の修正を確認。security-041・050 は問題なし。security-035・047〜049・051 は未確認のまま

**token-efficiency**
- token-072（修正・新規、深刻度高）: アイドル時の自動コンパクション（200K トークン以上を約54分放置、v2.1.290〜）が実在し、誤答選択肢1「定期的にコンテキストを再圧縮している」が事実に近くなった。解説の「再圧縮は要因として挙げられていない」も誤り。根拠: https://code.claude.com/docs/en/costs
- token-008（修正の具体化）: 現行 costs の Background token usage は session recap、idle compaction、prompt suggestions。正解を「session recap や idle compaction などが放置中に少量のトークンを使う」に差し替え、`--resume` 用ジョブと「$0.04」を削除
- token-043（保留→修正、軽微）: `anthropic/maxResultSizeChars` 未宣言のMCPテキスト結果は50,000文字超でファイル保存される（v2.1.346）。正解は成立。括弧書きに追記
- token-066（既出項目4に追記）: `/autocompact` の値の上限は「モデルのコンテキストウィンドウで頭打ち」で、解説の「100K〜1M」は不正確
- token-055（未確認のまま）: 現行の「Resume this conversation?」ダイアログは Resume / Start a new conversation。問題の「Resume full session as-is」という選択肢名と「1時間・10万トークン超」の閾値は docs・changelog（2.1.280〜351）に見つからないが、「Resume from summary」は別ダイアログとして残るため、誤りとは断定できない。削除せず保留（未確認）とする。basic-032 と同系統の論点
- token-039 は確認済み。token-034・033・044〜050・059 は未確認のまま

### 12.3 公式で確認できず保留・未確認のまま残すもの
- 保留（8）: harness-058、recent-029、security-024・072、slash-040・052・009系（`/usage` のUltra）・066
- 未確認（主なもの）: token-055、token-034、token-033、token-044〜050・059、security-035・047〜049・051、prompt-050・052・072・041〜045、recent-075・006、feature-062・061・049、basic-067（100件）・basic-060（`--settings`）
- 推測で確定した判定はない


## 13. 問題JSONへの反映結果（2026-12-17）

第11節の方針に従い反映した。第2〜12節の問題数は反映前の610問。反映後は608問（削除2）。

### 13.1 件数
- 修正: 62項目（第11節のとおり）。うち feature-054 は、指摘にはない選択肢側の限定（「Bashだけの変更は戻せない」）も併せて行った
- 削除: 2問（basic-038、security-061）。いずれも他問題の解説からの参照はなかった。IDは再利用していない
- 入れ替え（recent-features、updatePolicy=replace）: 8問削除・8問追加。nextIdSeq 87→95。総数は61問のまま
- 変更しなかったもの: 保留8項目（harness-058、recent-029、security-024・072、slash-009系・040・052・066）と、未確認のもの。security-079・basic-050 の追記のうち、basic-050 は解説に1文を追記した

### 13.2 recent-features の入れ替え
削除（8）: recent-069, 060, 058, 051, 065, 066, 032, 071。理由: self-hosted-runner の運用細部（058・051）、channel の request_id の文字種（060）、`CLAUDE_CODE_MESSAGING_TOKEN`（069）、marketplace `command` ソース（065・066）、Artifact 無効化の否定形トリビア（032）、sandbox.ripgrep のスコープ（071。029 と論点が重複）など、直近の新機能として学習価値が低い、または他問題と重複するもの。クロスセッション系は13問に偏っていたため、069 を外して圧縮した。

追加（8）と出典（すべて公式）:

| ID | レベル | 内容 | 出典 |
|---|---|---|---|
| recent-087 | advanced | サンドボックスが認証情報を既定で隠す（v2.1.341〜） | https://code.claude.com/docs/en/sandbox-reference |
| recent-088 | intermediate | 繰り返しタスクの期限 7日→30日（v2.1.330〜） | https://code.claude.com/docs/en/scheduled-tasks |
| recent-089 | advanced | MCPイベント購読（公開ベータ） | https://code.claude.com/docs/en/mcp |
| recent-090 | intermediate | MCPツール呼び出しの自動バックグラウンド化 | https://code.claude.com/docs/en/mcp |
| recent-091 | advanced | hook の `onFailure: "block"` | https://code.claude.com/docs/en/hooks |
| recent-092 | intermediate | `/code-review` の REVIEW.md 対応と既定の指摘絞り込み | https://code.claude.com/docs/en/code-review-local |
| recent-093 | advanced | `permissions.denyInsteadOfPrompting` | https://code.claude.com/docs/en/settings-reference 、https://code.claude.com/docs/en/settings |
| recent-094 | beginner | git アドレスからのプラグイン導入 | https://code.claude.com/docs/en/discover-plugins |

採用しなかった候補: アイドル時の自動コンパクション（token-072 で扱うため重複）、Claude Platform 組み込みプラグイン（公式ドキュメントで裏取りできない）、`/eval-builder`（ベータで本文未取得）。MCPイベント購読・MCPタスクは changelog と公式ページで版番号が食い違うため、問題文に版番号を入れていない。

### 13.3 最終問題数
| 領域 | 反映前 | 反映後 |
|---|---|---|
| basic-operations | 77 | 76 |
| feature-usage | 81 | 81 |
| harness-design | 74 | 74 |
| prompt-design | 79 | 79 |
| recent-features | 61 | 61 |
| security-permissions | 82 | 81 |
| slash-commands | 76 | 76 |
| token-efficiency | 80 | 80 |
| 合計 | 610 | 608 |

各レベル10問以上（最少は recent-features の expert 12問）。ID は全領域で一意（608）。

### 13.4 検証
- `node --test`: 109件すべて成功
- 全領域のスキーマ・ID一意性・choices4要素かつ重複なし・correctIndex 範囲・各レベル10問以上を node で確認
- 静的サーバー（`python3 -m http.server`）で index.html・quiz.html・result.html と全8領域の JSON が HTTP 200 で取得でき、画面側ロジック（`selectQuestions`・`shuffleChoices`・`scoreStage`）で全32ステージが10問ずつ抽出できることを確認。ブラウザでの目視表示は未確認
- 残る注意: recent-features の correctIndex 分布は 0:22 / 1:14 / 2:13 / 3:12 と 0 に偏りが残る（既存の偏りで、今回の追加8問は 2・3 中心にして改善方向）
