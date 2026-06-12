# fuji-data

[Fuji アプリ](https://github.com/ryusei04-beep/Fuji)（富士山特化 登山アプリ）の規制情報配信データ。

- `regulations.json` — 入山規制・料金・時間・人数上限など（毎シーズン手動更新）
- アプリは起動時に raw URL から取得してキャッシュする。取得失敗時は同梱データで動作するため、配信停止しても安全。
- スキーマはアプリ側 `Fuji/Plan/RegulationInfo.swift` の Codable 定義が正本。`dataAsOf`（YYYY-MM-DD）が同梱より新しい場合のみ採用される。

> 規制値の出典は山梨県・静岡県の公式発表。更新時は `dataAsOf` を必ず進めること。
