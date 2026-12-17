# Claude Code 問題集 陳腐化検出 追補レポート（followup）

- 実行日: 2026-12-17（夜）
- ブランチ: fix/staleness-followup-2026-12-17（origin/main e6492ae から先行）
- 先行レポート: `2026-12-17-question-staleness.md`（上書きしていない）
- 実行モデル: メイン Sonnet 5.5。本文スクリーニングと一次照合は Haiku サブエージェント（最大2並列）。候補の最終判断・裏取り・編集はすべてメインで公式原文に当たって行った。

## 1. 保留8項目の決着

| # | 項目 | 決着 | 根拠 |
|---|------|------|------|
| 1 | harness-058 | 修正済み（eed20ca）・再点検で維持 | permission-modes.md「`"auto"` or `"bypassPermissions"` in `.claude/settings.json` or `.claude/settings.local.json` … doesn't take effect」。bypassPermissions が対象になったのは CHANGELOG 2.1.257。<https://code.claude.com/docs/en/permission-modes> |
| 2 | recent-029 | 修正済み・維持 | settings-reference `sandbox.network.strictAllowlist`「Scope: User or managed, and `--settings`. A repository can't turn it on or off」。<https://code.claude.com/docs/en/settings-reference#sandbox-network-strictallowlist> |
| 3 | security-024 | 確認不能（断定を避ける形で維持）。今回、解説の文言を整理 | permission-modes は `acceptEdits` の自動承認に `mv` を挙げる一方、CHANGELOG 2.1.340 は「accept edits モードは `mv` のたびに確認する」。公式同士が食い違うため、問題は `mv` を根拠にせず、`mkdir`/`touch`/`cp` で成立する。実機確認は行っていない（版・実行形態で結果が変わり、使い捨て環境でも断定できないため） |
| 4 | security-072 | 修正済み・維持 | sandbox-admin-config「`filesystem.allowRead`: Set `filesystem.allowManagedReadPathsOnly` to `true`」。<https://code.claude.com/docs/en/sandbox-admin-config> |
| 5 | slash-040 | 修正済み・維持 | CHANGELOG 2.1.285（System tasks 行）、2.1.319（Earlier in this session 行）、2.1.329（定期タスク・/loop・goal・fork を /tasks に追加） |
| 6 | slash-052 | 修正済み・維持 | model-config.md「When you set a level with `/effort` in a `-p` run, Claude Code applies it to that session only」。版 v2.1.205 は CHANGELOG 2.1.205 の周辺記述にとどまり、`-p` での `/effort` 導入を直接述べた行は見つからなかった（版数の根拠は弱い） |
| 7 | slash-009 / 030 / 021（1項目） | 修正済み・維持 | `/stats` が `/usage` のエイリアス（commands.md）。Ultra プランの内訳対象も反映 |
| 8 | slash-066 | 修正済み・維持 | settings-reference `disableSkillShellExecution`「from user, project, plugin, synced, or additional-directory sources」 |

## 2. 全文照合の範囲と数

### 2.1 公式 CHANGELOG（anthropics/claude-code）
- 取得: 1回（`raw/CHANGELOG.md`、1,669,036 バイト）。取得時点の最新版は 2.1.351。再取得して比較したところ新しい版はなく、先頭3版も同一。
- 範囲: 2.1.186〜2.1.351。実在する版は 140 版（欠番26: 188, 189, 192, 194, 213, 230, 242, 244, 249, 253〜256, 262, 264, 279, 297, 298, 313, 315, 320, 324, 338, 342, 343, 344）。
- **2.1.342〜344 は CHANGELOG.md にも changelog-docs.md にも存在しない（欠番）**。「slash-commands の 2.1.342〜344 欠落」は版が存在しないことによる。範囲には明示的に含めたが、読む行は0。
- 箇条書き総数 8,844。チャンク20個（c01〜c20）の合計も 8,844。版ごとの箇条書き数とチャンク内の件数は全版で一致、連番の欠落・重複なし（スクリプト検算）。出力行数も各チャンクで一致。
- 全行を分類した（読んだ行数 = 8,844。分類は Haiku が行い、K 判定は「迷ったら K」の方針）。

| 分類 | 件数 | 意味 |
|------|------|------|
| K（候補） | 1,850 | 仕様・既定値・数値・挙動の変更の可能性 |
| U | 2,179 | 画面・IDE・プラットフォーム固有の不具合修正 |
| B | 1,906 | 仕様不変の不具合修正・性能 |
| N | 2,909 | 問題集の領域外 |

- K 1,850 件のうち、バッククォート識別子が608問のいずれかと一致したもの: 697 件、対象問題 290 問（延べ 3,707 対）。この 290 問を Haiku が箇条書きと突き合わせ、候補 23 行を挙げた（出力 p01〜p13）。
- **機械照合のみ（識別子を共有しない K 約 1,150 件）は、問題との個別の突き合わせを行っていない。** 識別子を持たない概念レベルの変更はここで漏れ得る。

### 2.2 公式ドキュメント
全ページを1回ずつ取得し、チャンクに分割して全チャンクを Haiku が最後まで読んで照合した（メインは候補の原文を再確認）。

| ページ | 文字数 | 見出し数 | チャンク数 |
|--------|-------:|--------:|----------:|
| hooks | 306,127 | 202 | 6 |
| mcp | 194,767 | 159 | 4 |
| settings-reference | 493,687 | 331 | 9 |
| sub-agents | 113,704 | 78 | 3 |
| sandbox-admin-config | 17,650 | 12 | 1 |
| 合計 | 1,125,935 | 782 | 23 |

- 23チャンク全部の出力が存在する。ただし各チャンクに渡した問題は、識別子の一致が強い上位28問に限る（照合対象は全608問ではない）。
- Haiku の「読了」は自己申告で、読み漏れは検証できていない。引用の実在は機械的に確認した（5語連続一致）。

### 2.3 候補の裏取り結果
Haiku の候補は CHANGELOG 由来 約25問・ドキュメント由来 約14問。メインが原文で確認し、**反映したのは第3.1節の8問**（ベストプラクティス観点の反映は第3.2節で別に集計）。多くは CHANGELOG と公式ドキュメントの食い違い（ドキュメントの更新が遅い）か誤検出だった。

## 3. 新たに見つかった陳腐化と反映（全ID）

### 3.1 CHANGELOG・ドキュメント照合（ベストプラクティス以外）
| ID | 内容 | 根拠 |
|----|------|------|
| harness-003, feature-071 | `CLAUDE_CONFIG_DIR` 設定時は `~/.claude` の指示ファイルが読まれなくなる条件を解説に追記 | memory.md「instruction files in `~/.claude` can stop loading in v2.1.347 or later」 |
| security-069 | 未信頼フォルダの `--add-dir`/`/add-dir` は対話端末で先にトラスト確認（v2.1.326以降）を追記 | permissions.md「Claude Code asks you to trust it first. Requires … v2.1.326」 |
| token-067 | 「あふれる分だけ遅延」を修正（10%未満で先読み、10%以上でツール検索が有効）。選択肢と解説を修正 | mcp.md `ENABLE_TOOL_SEARCH` 表 |
| feature-039 | `defer` の説明を修正（`-p` 連携で一時停止・再開する値。対話端末のメイン会話では通常の権限フロー） | hooks.md PreToolUse の defer 節 |
| slash-041 | 「永続化されるのは ultracode キー」を修正（Claude Code は読むだけで書かない） | settings-reference `ultracode` |
| recent-049 | `tlsTerminate` だけが必須ではない（平文HTTPのテスト網では `allowPlaintextInject`）を反映 | settings-reference sandbox credentials |
| token-055 | 現行の「Resume this conversation?」ダイアログ仕様に差し替え（第5節） | sessions.md |

反映合計（このセクション）: 8問（harness-003, feature-071, security-069, token-067, feature-039, slash-041, recent-049, token-055）。

### 3.2 ベストプラクティス転換の観点（分けて集計）
原文: `https://code.claude.com/docs/en/best-practices`（取得）、`https://claude.dev/blog/rethinking-claude-code-best-practices/`（取得。2026-12-16 公開）。blog の実験数値（承認の見落とし率 14%、auto mode の遮断率 89% 等）や「強調の逆効果」の断定は問題文に入れていない。

洗い出し: 問題文・選択肢・解説を正規表現で走査（大文字強調、/clear・/compact、サブエージェントの用途、allow ルール、探索→計画→実装、think hard/ultrathink、auto mode 等）。語の広い一致 156 問 → 精査対象 約60問を目視。

| 区分 | 件数 | ID と理由 |
|------|-----:|----------|
| 反映 | 3 | **prompt-070**: 解説の「IMPORTANT/YOU MUST は追従性を高める工夫」を、現行 best-practices「piling on emphasis mostly makes Claude over-apply the rule」と「例外のない規則は hook/deny へ」に差し替え。**prompt-071**: 設問の「公式が最重要と位置づける」を、原文に最重要の表現がないため「Give Claude a check to run として勧める」に修正。**security-024**: 解説の文言整理（第1節 #3） |
| 保留（維持） | 6 | **basic-042**（探索→計画→実装→コミット）: 現行 best-practices に4段階の記述自体がなく、他の公式ページ（common-workflows 等）は未取得のため古いと断定できない。**feature-009, feature-019, token-030, prompt-013, prompt-050**（サブエージェントでコンテキストを圧迫しない）: 現行は「文脈枯渇対策」としては勧めないが「noisy output を主会話から隔離」は有効な用途として明記されており、これらの設問はその用途に当たるため事実として誤りではない |
| 該当なし（現行と整合） | — | /clear（prompt-047, 073, token-001, slash-001 ほか）、auto mode が既定（security-066 ほか）、allow ルール関連（security-056, 075, 079）、思考関連（token-035, 063）は現行公式と矛盾なし。「think hard」型の問題は存在しない |

見つけた候補（反映3＋保留6＝9問）。反映の公式根拠: best-practices「What you can stop doing」表。

## 4. 公式同士の食い違い・版数のずれ（問題は変更せず記録のみ）
- harness-058, recent-081, security-066: 「v2.1.283 以降は全プラン・全プロバイダーで auto が既定」。permission-modes は 2.1.283、CHANGELOG は 2.1.283（第三者プロバイダ・テレメトリ無効のみ）→ 2.1.284（全プラン・全プロバイダー）。docs 準拠で維持。
- recent-092: 「v2.1.339 以降」（code-review ドキュメントの `--include-nits` 要件）と CHANGELOG 2.1.348（既定で非表示に変更）。docs 準拠で維持。
- recent-094: ドキュメントは「git アドレスは確認なしで導入し `/reload-plugins` を実行」。CHANGELOG 2.1.339 は開いたセッションが自動読み込み。docs 準拠で維持。
- recent-052: ドキュメントは「at least 20」、CHANGELOG 2.1.349 は既定 64（メモリ4GB以下は32）。「少なくとも20」は成立するため維持。
- token-043: CHANGELOG 2.1.346 は background MCP tools、mcp.md は全 MCP ツールの 50,000 文字。docs 準拠で維持。
- token-080: 解説の「v2.1.324」はモデル設定ドキュメントの記載どおり（CHANGELOG は 2.1.325）。維持。
- security-074: CHANGELOG 2.1.349「Claude's `git status`, `diff` and `log` ask first」は permissions.md の読み取り専用コマンド一覧と整合せず、対象（Claude 自身の内部実行か Bash か）が不明。維持。
- recent-075: modelPicker は CHANGELOG 2.1.243（Added）、settings-reference は 2.1.242 以降。CHANGELOG 準拠で維持。
- harness-038（既定3階層ネスト）は sub-agents.md「up to three layers」と一致。CHANGELOG 2.1.217 の「既定でネストしない」は古い記述で、現行ドキュメントが正。
- Haiku が誤検出と判明: basic-024, prompt-079, slash-017（checkpointing.md が現行の記述と一致）、recent-090（mcp.md は subagent 呼び出しを移行対象外と明記）、recent-013, recent-085, security-077, slash-035, recent-079, security-034（表記の差）、basic-069（検証不能）、recent-078（60秒再利用の細部）。

## 5. 第10・12.3節の未確認の決着
| ID | 結果 |
|----|------|
| token-055 | 決着（差し替え）。現行 sessions.md は「Resume this conversation?」（Resume / Start a new conversation）と別ダイアログ「Resume from summary」のみで、旧問題の「Resume full session as-is」「1時間・10万トークン」は確認できなかった。同じ ID を現行仕様の設問（見積もりの意味・選択肢・/resume での再開）に差し替え。解説は公式原文に基づく |
| recent-075 | 版は CHANGELOG 2.1.243（Added）で確認。ドキュメントは 2.1.242 と記載。問題は維持（第4節） |
| recent-006 | 「v2.1.161」下限の公式根拠は見つからず、未確認のまま |
| basic-067（100件）, basic-060（`--settings` の語句） | 公式根拠が見つからず、未確認のまま |
| security-035・047〜049・051、token-033・034・044〜050・059、prompt-041〜045・052・072、feature-049・061・062 | 今回は個別に再確認していない。未確認のまま |

## 6. 最終問題数
608問（変更なし。追加・削除なし）。領域別: basic-operations 76, feature-usage 81, harness-design 74, prompt-design 79, recent-features 61, security-permissions 81, slash-commands 76, token-efficiency 80。

recent-features の追加は行わなかった（件数稼ぎをしない方針）。ドキュメント照合で Haiku が挙げた新機能候補 112 件（hooks/mcp/settings ほか）は、学習価値の判定と公式原文の裏取りを今回行っていないため、追加していない。

## 7. 検証結果と限界
最終版（上記6コミット適用後）で実施した。
- 全608問: スキーマ、ID一意性（重複0）、choices 4要素・重複なし、correctIndex 範囲、問題文・解説の非空: 全件OK。各領域×レベルの最小は12問（recent-features expert）で10問以上を満たす。
- `node --test`: 109件、109通過、0失敗。
- ローカル静的配信（python3 http.server）: index.html / quiz.html / result.html / js / 全8JSON が 200・JSONとして解析可。画面側の `selectQuestions` で全8領域×4レベル=32ステージを抽出し、各10問を確認。
- ヘッドレス Chrome（--dump-dom）で index.html のタイトル・「進捗」見出しと quiz.html のボタン描画を確認。問題文の描画・回答操作までの目視確認は行っていない（ブラウザ目視は未確認）。
- 差分は data/questions/*.json 7ファイルと本レポートのみ。秘密・個人情報の混入なし（grep）。
- 限界: Haiku の「読了」は自己申告。K 1,850 件のうち識別子を持たない約1,150件は問題との個別突合なし。ドキュメント照合は各チャンク上位28問のみ。

## 8. ローカルコミット（origin/main e6492ae 以降）
- eed20ca 保留8項目の修正（先行作業）
- f7cd95e ベストプラクティス転換: prompt-070/071, security-024
- bb4708d harness-003, feature-071, security-069
- 31c31d2 token-067, feature-039
- 93662f9 token-055
- 246dd39 slash-041, recent-049
- 本レポートの追加コミット（2d6bf88）と件数表記の訂正コミット
