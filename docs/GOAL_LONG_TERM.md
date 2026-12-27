# dify — 長期方針の見直し

計画確認日: 2026-12-27 (JST)。基準: nobu007/dify main e714c0ddad9a94843a8f0d8b3e03bcdb6c861ecb。
文書の役割: 全体計画（長期）。短期計画は ORDER.md、実行分解とStatusは docs/MILESTONES.md、入口は docs/GOAL.md。

## 目的と変更してはいけない条件

- 目的: ownerはこのforkに固有の目的を定めていない。既存の正本は上流Difyの README.md / AGENTS.md と、AUTOMATION.md の「fleet運用対象外・発火と運用の正本は上流」宣言。目的を新設しない。
- 最終的な成果と判定範囲: 本forkでownerが承認した成果は現時点でない。
- 保護制約・資源・権限: 上流由来ファイル（製品コード、AGENTS.md、README.md、CI）を変更しない。上流へのpush・PR・issue操作をしない（LOOP.md 禁止事項）。履歴改変・force-pushをしない。
- 他担当/外部システムとの責務境界: 製品開発と運用は上流 langgenius/dify が所管。本repoはfork側の管理文書（LOOP.md、AUTOMATION.md、docs/GOAL.md、docs/GOAL_LONG_TERM.md、ORDER.md、docs/MILESTONES.md、docs/DOT.md、REPO_METADATA.json、docs/llm-wiki/relations.md）だけを持つ。

## 事業ゴールと計画IDの対応

|Plan ID|Business ID|Goal ID@Revision|Business Activity ID|許可済みTask/Receipt Ref|対象範囲|計画ノード|
|---|---|---|---|---|---|---|
|DIFY-PLAN-001|none（Task Packetに事業参照なし）|none|none|OI-20261227-179（skill application）|上記のfork側管理文書のみ|owner目的が未定義のため実行可能なWorkなし。待機と解除条件を維持する|

IDはTask Packetで提供された値だけを記す。事業参照がないため `none` とし、リポの既存目的（README.md / AUTOMATION.md）に接続する。
この表のID列が計画キー（repository ID `dify` + Plan ID `DIFY-PLAN-001`）。HEAD、日付、説明文、Work状態はキーに含めない。
当該計画を再評価する条件: (1) ownerがfork固有の目的・制約を指示する、(2) AUTOMATION.md の対象外宣言または上流関係が変わる、(3) fork側管理文書へ影響する共通契約変更がある、(4) リンク欠落・重複を検出した。計画キーと受入証拠が有効で対象範囲に差分がなければ全体を再分析しない。

## 全体構造と現在地

|実際の経路/責務|コード・契約|実装/受入/運転の状態|証拠と観測日|残る原因|
|---|---|---|---|---|
|上流Dify製品（API、Web、デプロイ、CLI、agent、E2E）|api/、web/、docker/、cli/、dify-agent/、e2e/|実装済み（上流由来）。本forkでの独自受入・運転証拠なし|2026-12-27 観測: main e714c0d の履歴でfork側独有は管理文書の4コミット（e714c0dda、cc9586150、b0847a5fc、561051223）。その直下 38554c5f3 は上流PR #20704|owner目的が未定義|
|fork側の運用宣言|AUTOMATION.md、LOOP.md|宣言済み。fleet運用対象外、発火0本|同上|対象外宣言が継続|
|計画・ゴール面|docs/GOAL_LONG_TERM.md、ORDER.md、docs/GOAL.md、docs/MILESTONES.md、docs/DOT.md、REPO_METADATA.json|本コミットで新設。待機状態|同上|解除条件が未充足|

## 以前の計画から変える判断

|以前の前提・順序|最新の事実|維持/変更/後回し/終了|理由・影響先|
|---|---|---|---|
|計画正本が未配置|docs/GOAL_LONG_TERM.md と ORDER.md が存在しない|変更: 本書と ORDER.md を新設|どちらかの正本が欠けていれば変更不要と判定しない。影響先: docs/GOAL.md、docs/MILESTONES.md、REPO_METADATA.json|
|実行可能なWorkを置きうる|owner目的が未定義で、AUTOMATION.md がfleet運用対象外を宣言|維持: ready Workを置かない|架空のready Workを作らない。docs/GOAL.md の Active Goal と Next Action は none|
|上流由来ファイルへGOALフックを追加する|AGENTS.md は上流の正本|後回し: 変更しない|上流との差分を管理文書に限定する。LOOP.md がすでに docs/GOAL.md を読む手順を持つ|

## 到達状態から逆算した段階

|段階|利用者が得る成果|必要な証拠|未達原因・依存|次の実行波に進む条件|
|---|---|---|---|---|
|S0（現在）待機|誤った開発が走らない。待機根拠と解除条件が機械照合できる|check-readiness が waiting を返す|owner目的が未定義（外部依存）|—|
|S1 目的確定|owner承認済みのfork固有目的と制約|owner指示の正本|owner判断|ownerが目的を指示する|
|S2 計画化|S1からPlan IDとWork IDを導出|更新された本書、ORDER.md、docs/MILESTONES.md|S1の完了|S1の証拠が本書に記録される|

現在の実行波は docs/MILESTONES.md に定義する。現時点で ready Work は0件。遠い段階の実装詳細は、入力・必要性が確定した時に分割する。
