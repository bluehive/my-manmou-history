---
type: archive-index
title: 岐阜・満蒙開拓アーカイブ
description: 岐阜市・日中友好庭園と満蒙開拓青少年義勇軍関連記念碑の調査リポジトリ
tags: [岐阜, 日中友好庭園, 満蒙開拓青少年義勇軍, 記念碑]
---

# 岐阜・満蒙開拓アーカイブ

岐阜市の日中友好庭園と、園内および周辺にある満蒙開拓青少年義勇軍関連の記念碑について、歴史的背景、建立経緯、関係者、碑文、現地写真、参考資料を体系的に収集・保存する調査リポジトリです。

- 開始日: 2026-12-28
- 状態: initial（初期調査。現地確認は未実施）
- 公開設定: 公開（2026-12-29に作成）。個人情報や著作権上の問題がある資料、氏名一覧の翻刻などは、公開範囲を判断するまで入れない。

## 調査対象（初期）

1. 満蒙開拓青少年義勇軍・田中中隊之碑（拓魂）— [monuments/tanaka-chutai.md](monuments/tanaka-chutai.md)
2. 『青春の道程』（1992年）— [sources/seishun-no-michinori.md](sources/seishun-no-michinori.md)
3. 中国人殉難者之碑 — [monuments/chinese-martyrs.md](monuments/chinese-martyrs.md)
4. 岐阜県知事・平野三郎と建立事業の関係 — [docs/hirano-saburo.md](docs/hirano-saburo.md)
5. 日中友好庭園の成立経緯 — [garden/nichu-yuko-teien.md](garden/nichu-yuko-teien.md)

関連する栗田・横山・伊藤中隊の碑は [monuments/related-monuments.md](monuments/related-monuments.md) に入口だけ置く。

## 構成

| ディレクトリ | 内容 |
|---|---|
| `docs/` | 調査報告・歴史的背景・人物 |
| `monuments/` | 記念碑ごとの調査記録 |
| `garden/` | 日中友好庭園の沿革・施設 |
| `photos/` | 現地写真と撮影情報（原本保存） |
| `sources/` | 書籍・公文書・Web資料の書誌情報 |
| `timeline/` | 年表 |
| `notes/` | 未確認事項・調査メモ |
| `maps/` | [OpenStreetMap](https://www.openstreetmap.org/about/eng) との連動（予定）の準備。対象一覧と座標記録の置き場 |

## 地図との連動（予定）

各碑・庭園の位置をOpenStreetMapと対応づける予定です。既存オブジェクトがあればOSM IDとリンクを記録し、なければ現地調査で確認した位置をもとに追加を検討します。座標は現地で確認したものだけを入れ、他の地図サービスからの転記はしません。準備フォルダは [maps/](maps/README.md) です。

## 記録方針

- **事実 / 史料からの引用 / 推定 / 未確認** を各ファイル内で見出し・ラベルで区別する。推測による史実の補完はしない。
- 出典には URL、発行者、刊行年、参照日を記録する（[sources/bibliography.md](sources/bibliography.md)）。
- 写真は原本を保存し、撮影場所・対象・撮影日を付記する（[photos/README.md](photos/README.md)）。
- 歴史的評価を一面的にせず、行政資料、当事者の証言、研究論文を照合する。
- 数値が史料間で食い違う場合は、どちらかに寄せず両方を残して未解決事項に回す。

## 進捗（2026-12-29）

- [x] リポジトリとディレクトリ構成を作成
- [x] 初期調査対象5件の入口記録を作成（Web上の公開資料のみ。現地・図書館確認は未実施）
- [x] 年表の初版と未確認事項リストを作成
- [ ] 現地調査（碑文の実物照合、写真撮影、位置記録）
- [ ] 『青春の道程』の所蔵確認（岐阜県図書館・岐阜市立図書館・国立国会図書館）
- [ ] 『中国人殉難者の碑 建設の記録』（1973年）の確認
- [x] リポジトリ作成（公開、BSD 2-Clause）
- [x] OpenStreetMap連動の準備フォルダ（maps/）を作成
- [ ] OpenStreetMap上の既存オブジェクト確認と、現地での位置記録
- [ ] 氏名一覧・写真など、公開範囲の判断が要る資料の扱い
