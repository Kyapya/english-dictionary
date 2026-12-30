# 複数語の公開

通常工程と状態の意味は `docs/workflow_integrity.md` に従う。
最新mainを基点とする専用branchを使い、他語の未完了作業を記事PRに混ぜない。
同じ語の未統合変更があれば、別の完成版を競合して作らず、その差分を確認する。

点検・修正済みの語だけ `checked` / `true` にし、対応するqueue行を更新する。
PR単位で最新headのCI成功を確認してから、承認範囲内で順にマージする。
旧監査のrun、raw、失敗記録は公開のために書き換えない。

KyapyaTangoは検証済みのmainから複数語をまとめて取り込める。
連続改訂では最新の対象記事がサイトに反映されたことを確認する。
記事の点検完了、PRのマージ、GitHub Pagesの公開成功は別の事実として報告する。

旧queue/jobの版固定や公開用台帳は `docs/legacy_multi_word_publication.md` に保存し、
新しい通常作業には適用しない。
