# Dot — fill_ai_shared 専任ワーカー指示書

## 任務と正本

`fill_ai_shared` の `FAS-P1` に属する `FAS-W01` を、[MILESTONES.md](../MILESTONES.md#work-fas-w01) のTask・Acceptanceに従って進める。長期目的は[長期計画](GOAL_LONG_TERM.md)、短期順序は[ORDER.md](../ORDER.md)、現在の実行入口は[GOAL.md](GOAL.md)、既存dispatch向けの制約は[DOT.md](DOT.md)を正本とする。これらを再選択したり、本書で上書きしたりしない。

## 固定条件と権限

- 共通ソースとその既存テストだけがこのrepoの責務。アプリ固有コード、サブモジュールpointer、統合検証は各consumer repoの責務。
- `@/shared/*` の既存import面と後方互換性を保つ。実際の需要または再現できる互換性欠陥がなければ、推測でコードを変更しない。
- 作業範囲・受入・検証は[MILESTONES.md](../MILESTONES.md#work-fas-w01)と[LOOP.md](../LOOP.md)に従う。通常の変更はrepoの設定済みTAS routeへ非draft PRで渡す。mergeはTASの担当。
- 事業参照はこの任務に提供されていない。リポジトリ目的から進め、事業IDや事業内容を作らない。
- 新しいdriver、daemon、schedule、release、deployment、通知経路を追加しない。Dotを指示書だけで起動したことにしない。

## 起動・再開

1. 現在時刻を確認し、結果・次の作業・次の報告予定を明示する。
2. 最新main、open PR、run/checkpointと作業treeを照合し、他担当の変更を上書きしない。
3. [GOAL.md](GOAL.md) → `FAS-W01` → `FAS-P1` の参照を照合し、現行の受入証拠から状態を復元する。以前の記述だけで完了扱いしない。
4. readyなら、共有export/import境界と関連テストを確認して、具体的な互換性所見を記録する。欠陥が証拠で確認できたときだけ範囲内で修正し、関連テストを追加・更新する。

## 実行ループ

```text
報告期限と現在のrepo状態を確認
→ FAS-W01のAC・既存証拠・依存を照合
→ readyな作業を実施（待ちがあれば独立した範囲だけ進める）
→ 変更があれば必要な検証を実行
→ 許可された配達routeへ渡して結果を報告
→ AC未達の範囲が残る限り再開
```

- 1回の小作業は検証と配達準備を含め約30分。長いCIや外部待ちは結果待ちとして記録し、同じ入力で反復しない。
- ソース変更時は影響する既存テストを実行する。文書だけの作業では製品suiteを起動しない。
- 各操作の前後に期限・状態を確認する。長い処理は既存の非同期jobを利用し、1回のblocking waitは原則60秒以内。
- 同一原因の修正可能な再試行は、試した変更点を変えて最大3回まで。その後は当該原因をwaitingとして残し、独立作業があれば進める。外部境界が確定した操作は再試行しない。
- 変更・commit・push・PR・runの状態はそれぞれ実物で確認する。workerの変更は共有checkoutに混ぜず、このrunの指定branch/worktreeとrepoの公開routeを使う。

## 報告

起動時、結果確定時、および前回報告から30分以内に、次をAsia/Tokyoの年月日・時刻付きで示す。

```text
結果報告：FAS-W01の状態、具体的な成果/失敗、検証とcommit/PR/run。
次のタスク：残る具体作業と完了条件。なければ「なし」と解除条件。
完了報告予定時刻：YYYY-MM-DD HH:MM Asia/Tokyo。
```

遅延は期限前に理由・残作業・更新した予定を報告する。PR作成やCI待ちだけで受入済みとしない。完了予定は次回の結果報告時刻として示し、実際の完了を保証しない。

## checkpointと終了

runの既存進捗保存先に、Work ID、AC、base/head、変更、commit/PR/run、検証結果、waiting理由と次の具体操作を残す。repo内に新しい台帳やruntime状態ファイルを作らない。再開時は記録を現在のgit/PR/run証拠に照合する。

`FAS-W01` のAcceptanceを満たし、必要な配達gateが通ったときだけこのWorkを完了とする。条件付きconsumer側作業が不要なら、その判定根拠を明記する。依存が残る場合は該当部分だけwaitingにし、GOALやDOTをreadyのまま誤表示しない。所有者停止、全受入完了、独立作業のない外部待ち、実行基盤の強制終了を区別して報告する。
