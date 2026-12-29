# webgate-adblock-list

まとめGateアプリ「記事内の広告を抑制」用のブロックリスト。

- `blocklist.json`: `{version, updated_at, domains[], css_selectors[]}`
- domains はサブドメインも対象。本文配信元やCDN全体は入れないこと。
- 更新時は version を上げ、updated_at を更新する。
- アプリは raw.githubusercontent.com から取得し、失敗時は内蔵リストを使う。
