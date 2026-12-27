# dify — マイルストーンと小作業

計画基準: 2026-12-27 (JST) / e714c0ddad9a94843a8f0d8b3e03bcdb6c861ecb。
長期方針: [docs/GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)。実装・受入正本: 上流の README.md / AGENTS.md（変更しない）。
専任ワーカー指示書: [docs/DOT.md](DOT.md)。
状態はこの基準時点の観測であり、実行時にmain/PR/runから再確認する。

## 構造と実行する範囲

fork側管理文書だけを計画対象とする。上流製品コード（api/、web/、docker/ ほか）は上流が所管し、本計画の対象外。

## Plan ID と Work ID

|Plan ID|計画ノード|Work IDs|
|---|---|---|
|DIFY-PLAN-001|owner目的の確定まで待機（waiting）|なし|

## マイルストーン

|ID|利用者が得る能力・成果|対象WP|完了ゲート|標準作業枠|
|---|---|---|---|---|
|MS-DIFY-001|待機根拠と解除条件が機械照合できる状態|なし（ready Work 0件）|check-readiness が waiting を返す|0枠|

## 作業カード

readyな作業カードはない。owner目的が未定義で、AUTOMATION.md がfleet運用対象外を宣言しているため、成果のないplaceholderや架空のWorkを作らない。

## 完了と再計画

- 現在の実行波の終了条件: 実行波なし。
- 再計画条件: docs/GOAL_LONG_TERM.md の再評価条件と同じ。解除時は Plan ID DIFY-PLAN-001 を再利用し、Work IDを新設する。
- 実行時刻・commit/hash・PR・runは実行元から取得する。欠測を0で埋めない。
